# 이미지 캐싱 — 메모리 전용 URLDataCache

## 배경

이슈 [#213](https://github.com/APP-iOS7/MyiApp/issues/213)을 보면서 이미지 로딩에 두 가지 비효율이 있다는 걸 확인했다.

1. 같은 원격 이미지가 화면 재마운트마다 다시 다운로드됨 (캐싱 부재)
2. 업로드 직후 같은 이미지를 또 다운로드함 (업로드/다운로드 분리)

## 목표

> "같은 URL을 두 번째 호출하면 네트워크를 안 탄다"

## 설계 결정

작은 캐시 하나를 만들 때도 결정할 지점이 꽤 있었다.

각 지점마다 **어떤 선택지가 있었고**, **어떤 기준으로 비교했으며**, **왜 최종안을 골랐는지** 정리한다.

---

### 직접 구현 vs 라이브러리

**옵션**

- Kingfisher / SDWebImage / Nuke
- 직접 구현

**판단 기준**

| 기준              | 의미                                         |
|-------------------|----------------------------------------------|
| 의존성 무게       | 외부 SPM 모듈, 빌드 시간, lock 파일 영향     |
| 마이그레이션 비용 | 라이브러리 변경/폐기 시 리스크               |
| 단순함            | 표시 frame 70~100x100, 변환 없음, 4곳만 사용 |
| 학습 가치         | 코드를 직접 만지면서 얻는 이해               |

**검토 흐름**

Kingfisher는 prefetch, 변환, processor 체인, indicator까지 제공하는 풀 기능 라이브러리다. 하지만 이번 요구사항에서는 대부분 쓰지 않는다.

외부 모듈을 추가하면 lock 파일이 바뀌고, 나중에 라이브러리를 걷어낼 때도 비용이 생긴다. 반면 지금 필요한 기능은 수십 줄짜리 actor 하나로 충분히 만들 수 있다.

**선택**: 직접 구현.

**언제 직접 구현이 부적합한가**: 다중 변환(블러/다운샘플/포맷 변환), 복잡한 prefetch/cancel, 이미지 처리 파이프라인이 핵심 기능인 앱.

---

### 동시성 모델 — actor / class+lock / @MainActor / GlobalActor

| 방식                                       | 핵심                     |
|--------------------------------------------|--------------------------|
| `actor`                                    | Swift 동시성 자동 직렬화 |
| `final class` + `NSLock` / `DispatchQueue` | 락 직접 잡고 풀기        |
| `@MainActor` final class                   | 메인 스레드에 격리       |
| 커스텀 `GlobalActor`                       | 별도 격리 도메인 정의    |

**판단 기준**

| 기준                    | 의미                                       |
|-------------------------|--------------------------------------------|
| 가변 상태 보호의 강제력 | 컴파일러가 막아주는가, 런타임 책임인가     |
| 호출 컨텍스트 자유도    | 메인에서만? 어디서나?                      |
| race 위험               | check-then-act 같은 복합 동작에서 안전한가 |

**검토 흐름**

- **class + lock**: 가능하지만 락을 잡고 푸는 일을 개발자가 직접 챙겨야 한다. 나중에 메서드가 늘어나면 빠뜨리기 쉽고, 컴파일러가 막아주지도 않는다.
- **@MainActor**: 네트워크 대기 자체가 메인 스레드를 막지는 않지만, 캐시 상태 접근을 UI actor에 묶는 설계가 된다. 인프라 코드 격리로는 과하다.
- **GlobalActor**: 우리는 캐시 인스턴스 하나만 보호하면 충분하다. 별도의 글로벌 격리 도메인을 만들 이유가 크지 않다.
- **actor**: 컴파일 타임에 격리를 강제하고, `await`로 멈춤 지점도 눈에 보인다. 메인 actor에 묶이지 않는 것도 장점이다.

**선택**: `actor`.

**언제 다른 게 더 자연스러운가**:
- 메인 스레드 강제가 자연스러운 UI-tightly-coupled 캐시 → `@MainActor`
- 여러 인스턴스를 같은 격리에 묶고 싶음 → `GlobalActor`
- 동기 + thread-safety 무시 가능한 단순 케이스 → 일반 class

> **주의 — actor reentrancy**: actor의 메서드는 `await` 지점에서 양보한다. 즉 `await URLSession.data(...)` 도중에 다른 호출자가 같은 메서드에 들어올 수 있다. 두 호출자가 같은 URL을 동시에 요청하면 둘 다 cache miss → 둘 다 다운로드.

---

### 자료구조 — Dictionary / NSCache / 커스텀 LRU

- `Dictionary<URL, Data>`
- `NSCache<NSURL, NSData>`
- 직접 LRU (linked list + map)

**판단 기준**

| 기준             | 의미                                              |
|------------------|---------------------------------------------------|
| 메모리 압박 대응 | 시스템이 메모리 압박 받을 때 자동 비우는가        |
| 한도 정책        | 개수? byte? 둘 다?                                |
| 구현 비용        | 우리가 짤 코드 양                                 |
| 키/값 타입       | Swift value type 직접 vs Objective-C class 캐스팅 |

**검토 흐름**

- **Dictionary**: 구현은 가장 단순하지만 무한히 커질 수 있다. 메모리 압박이 와도 자동으로 비워지지 않기 때문에 OOM 위험을 직접 관리해야 한다.
- **NSCache**: Foundation 표준 캐시다. `totalCostLimit`으로 byte 한도를 줄 수 있고, 시스템 메모리 압박 시 자동으로 비워진다. 다만 Objective-C 기반이라 `NSURL`/`NSData` 캐스팅이 필요하다.
- **커스텀 LRU**: evict 시점과 순서를 정확히 제어할 수 있다. 대신 지금 단계에서는 구현 비용이 과하다.

**선택**: NSCache.

**근거**:
- 메모리 압박 자동 대응 ← OS와의 협조가 가장 자연스럽다
- byte 한도(`totalCostLimit = 100MB`) 한 줄로 끝
- 구현 비용 0
- `as NSURL` / `as NSData` 캐스팅은 두 줄 — 감수할 만하다

**언제 커스텀 LRU**: NSCache의 evict 정책이 우리 요구와 어긋날 때. 예: 큰 이미지가 너무 빨리 비워진다, evict 순서를 정확히 제어해야 한다 등.

---

### NSCache의 cost 단위 — byte / 1 (count)

**옵션**

- `cost: data.count` (byte 한도)
- `cost: 1` (개수 한도)
- 무시(default = 0, `totalCostLimit` 의미 없어짐)

**판단**: byte. 이미지 응답 크기는 URL마다 차이가 크다. 개수 기준으로 제한하면 큰 응답이 캐시 용량을 빠르게 소모하는 상황을 막기 어렵다. byte 기준으로 잡으면 `totalCostLimit = 100 * 1024 * 1024`이 100MB 한도로 동작한다.

## 결과 코드

위 결정들을 모은 결과:

```swift
import Foundation

public actor URLDataCache {
    public static let shared = URLDataCache()

    private let memoryCache: NSCache<NSURL, NSData> = {
        let cache = NSCache<NSURL, NSData>()
        cache.totalCostLimit = 100 * 1024 * 1024
        return cache
    }()

    private init() {}

    public func data(for url: URL) async throws -> Data {
        if let cached = memoryCache.object(forKey: url as NSURL) {
            return cached as Data
        }

        let (data, response) = try await URLSession.shared.data(from: url)
        guard let httpResponse = response as? HTTPURLResponse,
              httpResponse.statusCode == 200,
              !data.isEmpty
        else {
            throw URLDataCacheError.invalidResponse
        }

        memoryCache.setObject(data as NSData, forKey: url as NSURL, cost: data.count)
        return data
    }
}

public enum URLDataCacheError: Error {
    case invalidResponse
}
```
