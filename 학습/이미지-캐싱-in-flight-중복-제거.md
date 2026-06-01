# 이미지 캐싱 — in-flight 중복 제거

## 배경

이전 단계까지의 캐시는 한 번 저장된 이미지를 다시 요청할 때는 잘 동작한다. 하지만 **같은 URL을 거의 동시에 요청하는 경우**에는 아직 비효율이 남아 있다.

`URLDataCache`는 actor지만, actor 메서드는 `await` 지점에서 다른 호출자에게 실행 기회를 넘긴다. 그래서 첫 번째 요청이 네트워크 다운로드를 기다리는 동안, 두 번째 요청이 같은 URL로 들어와 똑같이 cache miss를 보고 다운로드를 시작할 수 있다.

```
Task A: data(for: url) 진입 -> actor 격리
Task A: 메모리 miss, 디스크 miss
Task A: await URLSession.shared.data(...)  <- 여기서 actor 양보
                                              |
                                   Task B: data(for: url) 진입 가능
                                   Task B: 메모리 miss, 디스크 miss
                                   Task B: await URLSession.shared.data(...) <- B도 다운로드 시작
Task A: 다운로드 완료, 메모리/디스크 저장
Task B: 다운로드 완료, 메모리/디스크 또 저장
```

결과는 맞지만 네트워크 요청이 중복된다. 같은 화면에서 같은 URL을 4곳이 동시에 요청하면 네트워크 다운로드도 4번 나갈 수 있다.

## 목표

> "같은 URL이 동시에 요청되면 네트워크 다운로드는 한 번만 하고, 나머지는 그 결과를 같이 받는다"

## 설계 결정

### 공유 방식 — Task 저장 / 콜백 배열 / 상태 enum

**옵션**

| 방식                                     | 핵심                                              |
|------------------------------------------|---------------------------------------------------|
| `[URL: Task<Data, Error>]`               | 진행 중인 다운로드 Task 자체를 공유               |
| `[URL: [(Result<Data, Error>) -> Void]]` | 대기 중인 호출자를 콜백으로 모았다가 완료 시 호출 |
| 상태 enum 직접 관리                      | idle/loading/success/failure 상태를 직접 관리     |

**판단 기준**

| 기준                | 의미                                                   |
|---------------------|--------------------------------------------------------|
| Swift 동시성 정합성 | `async/await` 흐름과 자연스럽게 맞는가                 |
| 에러/취소 전달      | 성공뿐 아니라 throw, cancel도 같은 방식으로 전달되는가 |
| 구현 복잡도         | 별도 완료 통지 구조 없이 표현 가능한가                 |

**검토 흐름**

`Task<Data, Error>`는 한 번 만들어지면 결과를 한 번만 계산하고, 여러 호출자가 `task.value`를 await해도 같은 결과를 받는다. 이 특성을 쓰면 별도의 콜백 배열이나 상태 enum 없이도 “진행 중인 다운로드를 같이 기다리기”를 표현할 수 있다.

콜백 배열은 완료 시점에 모든 대기자를 깨워야 하고, 에러와 취소 전달도 직접 설계해야 한다. custom state enum도 가능하지만, 결국 내부에서 기다리는 사람들을 관리하는 별도 구조가 필요하다.

**선택**: 진행 중인 다운로드를 `[URL: Task<Data, Error>]`로 보관한다.

---

### in-flight 제거 시점 — `defer` / 분기별 제거

**옵션**

| 방식                    | 핵심                                          |
|-------------------------|-----------------------------------------------|
| 성공/실패 분기마다 제거 | 각 분기에서 `inflightFetches[url] = nil` 호출 |
| `defer`로 제거          | 함수가 끝나는 모든 경로에서 한 번에 제거      |

**검토 흐름**

in-flight Task는 다운로드가 끝나면 반드시 사전에서 제거해야 한다. 제거하지 않으면 다음 요청이 끝난 Task를 계속 참조하게 된다.

성공과 실패 분기마다 정리 코드를 넣을 수도 있지만, 경로가 늘어날수록 빠뜨리기 쉽다. `defer`를 쓰면 정상 종료, throw, cancel 모두 같은 정리 경로를 탄다.

```swift
defer { inflightFetches[url] = nil }
```

**선택**: `defer`로 in-flight 항목을 제거한다.

---

### 저장 책임 — fetch 내부 / `store` 메서드 분리

**옵션**

| 방식                  | 핵심                                                       |
|-----------------------|------------------------------------------------------------|
| fetch 내부에서만 저장 | 네트워크 다운로드 결과만 캐시에 기록                       |
| `store(_:for:)` 분리  | 외부에서도 같은 방식으로 메모리/디스크 캐시를 채울 수 있음 |

**검토 흐름**

`fetchAndStore`는 다운로드와 캐시 기록을 함께 처리한다. 그런데 다운로드 결과를 메모리/디스크에 적재하는 동작은 네트워크 fetch 내부에서만 필요한 일이 아니다. 업로드 직후 캐시를 미리 채우는 upload prime도 같은 저장 동작을 써야 한다.

그래서 `store(_:for:)`를 actor의 public 메서드로 분리했다. 이렇게 해두면 네트워크 fetch 내부 호출과 외부 prime 호출이 같은 진입점을 공유한다.

**선택**: 저장 동작을 `store(_:for:)`로 분리한다.

## 결과 코드

```swift
private var inflightFetches: [URL: Task<Data, Error>] = [:]

public func data(for url: URL) async throws -> Data {
    if let cached = URLDataMemoryCache.shared.data(for: url) {
        return cached
    }

    if let diskData = readFromDisk(for: url) {
        URLDataMemoryCache.shared.store(diskData, for: url)
        return diskData
    }

    if let existing = inflightFetches[url] {
        return try await existing.value
    }

    let task = Task { try await self.fetchAndStore(url: url) }
    inflightFetches[url] = task
    defer { inflightFetches[url] = nil }
    return try await task.value
}

private func fetchAndStore(url: URL) async throws -> Data {
    let (data, response) = try await URLSession.shared.data(from: url)
    guard let httpResponse = response as? HTTPURLResponse,
          (200 ... 299) ~= httpResponse.statusCode,
          !data.isEmpty
    else { throw URLDataCacheError.invalidResponse }

    store(data, for: url)
    return data
}

public func store(_ data: Data, for url: URL) {
    URLDataMemoryCache.shared.store(data, for: url)
    writeToDisk(data, for: url)
}
```