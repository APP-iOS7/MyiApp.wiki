# 이미지 캐싱 — in-flight 중복 제거

## 배경 — reentrancy 한계 해결

[메모리 전용 URLDataCache 위키의 동시성 모델 섹션](이미지-캐싱-메모리-전용-ImageCache.md#동시성-모델--actor--classlock--mainactor--globalactor)에서 짚었던 actor reentrancy 한계가 정확히 이 문제다.

```
Task A: data(for: url) 진입 → actor 격리
Task A: 메모리 miss, 디스크 miss
Task A: await URLSession.shared.data(...)  ← 여기서 actor 양보 ⭐
                                              ↓
                                   Task B: data(for: url) 진입 가능
                                   Task B: 메모리 miss, 디스크 miss
                                   Task B: await URLSession.shared.data(...) ← B도 다운로드 시작
Task A: 다운로드 완료, 메모리/디스크 저장
Task B: 다운로드 완료, 메모리/디스크 또 저장 (덮어쓰기)
```

같은 화면 4개가 동시에 떠서 같은 URL을 요청하면 **네트워크 4번**. 결과는 정확하지만 비효율적이다.

## 목표

> "같은 URL이 동시에 요청되면 첫 Task만 네트워크 다운로드, 나머지는 그 Task의 결과를 같이 받는다"

## 결과물

`Shared/Cache/URLDataCache.swift` 수정 — 20줄 추가, 1줄 변경.

## 핵심 아이디어 — Task 인스턴스 자체를 공유

같은 URL의 다운로드가 진행 중이면 **새 다운로드를 시작하지 않고 그 Task를 같이 await**한다.

| 상황 | inflightFetches[url] | 동작 |
|---|---|---|
| 첫 호출 | nil | Task 만들어 등록, await |
| 중복 호출 | 기존 Task 존재 | 그 Task를 await (네트워크 0회 추가) |
| Task 완료 | — | defer로 사전에서 제거 |

Task 인스턴스 자체를 공유하면 결과의 자동 공유는 Swift 동시성 런타임이 보장한다. 수동으로 broadcast할 필요가 없다.

## 핵심 코드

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

## 설계 결정 짚기

### 어디까지 dedup하나?

| 위치 | dedup 적용? | 이유 |
|---|---|---|
| 메모리 hit | ✗ | 이미 빠름 (μs) |
| 디스크 hit | ✗ | 이미 빠름 (ms), actor 안에서 동기 read |
| 네트워크 fetch | **✓** | 비용이 큰 경로, 중복이 가장 아깝다 |

inflight Task는 "네트워크 fetch + 저장" 흐름만 감싼다.

### 왜 `defer`로 inflight 제거하나?

```swift
defer { inflightFetches[url] = nil }
```

- **정상 종료**: defer 실행 → 사전에서 제거
- **에러 throw**: defer는 throw 도중에도 실행됨 → 사전에서 제거
- **Task cancel**: 같은 메커니즘

수동으로 정리 코드를 success/failure 분기마다 적으면 빠뜨리기 쉽다. defer 한 줄이 모든 경로를 처리한다.

### 왜 `store`를 별도 메서드로 분리했나?

`fetchAndStore`는 "다운로드 + 캐시 기록" 두 책임을 갖지만, 다운로드 결과를 메모리/디스크에 적재하는 동작 자체는 외부에서도 필요하다 — 업로드 prime이 정확히 이 시그니처를 그대로 쓴다.

`store(_:for:)`를 actor의 isolated 메서드로 분리해두면 `fetchAndStore` 내부 호출도 외부 prime 호출도 같은 진입점을 공유. 그래서 시그니처가 처음부터 public.

## 깊이 보기 — Task의 결과 공유 원리

`Task<Success, Failure>`는 한 번 생성되면 **결과를 한 번만 계산하고 모든 await 호출자에게 같은 값을 전달**한다.

```swift
let task = Task { /* heavy work */ return 42 }

// 동시에 100명이 await해도 work는 1번만 실행
async let a = task.value  // 42 받음
async let b = task.value  // 같은 42 받음
async let c = task.value  // 같은 42 받음
```

이게 Task의 핵심 속성이라 우리는 사전에 Task 인스턴스 하나만 보관하면 된다. broadcast/notification 같은 복잡한 메커니즘 불필요.

## 깊이 보기 — Race-free한 이유

actor 안에서 다음 두 줄은 **원자적으로 실행**된다 (await 없음):

```swift
let task = Task { ... }
inflightFetches[url] = task
```

즉 Task를 만들어 사전에 넣는 사이에 다른 호출자가 들어와 **같은 url을 nil로 보는 race**가 없다. actor 격리가 이를 보장한다.

actor 없이 일반 dictionary로 짰다면 락이 필요한 지점이지만, actor 안이라 자동으로 보호된다.