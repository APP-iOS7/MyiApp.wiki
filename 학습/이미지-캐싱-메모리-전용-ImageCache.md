# 이미지 캐싱 — Step 1: 메모리 전용 ImageCache

> 시리즈: 원격 이미지 캐싱 직접 구현
> 본 페이지는 시리즈 1단계 — **메모리 캐시 코어**를 만들기까지의 결정 격자를 회고한다.

## 1. 출발점

이슈 #213에서 두 가지 비효율이 명확해졌다.

1. 같은 원격 이미지가 화면 재마운트마다 다시 다운로드됨 (캐싱 부재)
2. 업로드 직후 같은 이미지를 또 다운로드함 (업로드/다운로드 분리)

이번 단계의 목표는 **가장 작은 동작하는 캐시**.

> "같은 URL을 두 번째 호출하면 네트워크를 안 탄다"

이 한 줄만 만족시킨다. 디스크 / SHA256 키 / LRU / in-flight 중복 제거 / 업로드 prime은 모두 후속 단계로 미뤘다.

## 2. 결정해야 했던 것들

작은 캐시 하나에도 손에 들고 있던 결정 포인트가 5개 있었다. 각각 **어떤 옵션이 있었고**, **어떤 기준으로 보았으며**, **왜 그걸 골랐는지** 회고한다.

---

### 2-1. 직접 구현 vs 라이브러리

**손에 들고 있던 옵션**

- Kingfisher / SDWebImage / Nuke 같은 성숙한 OSS
- 직접 구현

**판단 기준**

| 기준               | 의미                                         |
|--------------------|----------------------------------------------|
| 의존성 무게        | 외부 SPM 모듈, 빌드 시간, lock 파일 영향     |
| 마이그레이션 비용  | 라이브러리 변경/폐기 시 우리가 받을 충격     |
| 우리 요구의 단순함 | 표시 frame 70~100x100, 변환 없음, 4곳만 사용 |
| 학습 가치          | 코드를 직접 만지면서 얻는 이해               |

**검토 흐름**

Kingfisher는 prefetch / 변환 / processor 체인 / Indicator 등 풀 기능. 우리는 그 90%를 안 쓴다. 외부 모듈 도입 = lock 파일 갱신 + 추후 마이그레이션 부담. 학습 가치도 있고, 우리 요구의 단순함을 보면 수십 줄 actor 하나로 끝낼 수 있다.

**선택**: 직접 구현.

**언제 직접 구현이 부적합한가**: 다중 변환(블러/다운샘플/포맷 변환), 복잡한 prefetch/cancel, 이미지 처리 파이프라인이 핵심 기능인 앱. 우리는 해당 없음.

---

### 2-2. 동시성 모델 — actor / class+lock / @MainActor / GlobalActor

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

- **class + lock**: 가능하지만 락 잡기/풀기를 사람이 챙겨야 — 미래에 메서드 하나 추가할 때 빠뜨리기 쉬움. 컴파일러가 막아주지 않음.
- **@MainActor**: 다운로드 중에도 메인 점유. 작은 캐시여도 메인 부담 누적. UI와 가깝지만 인프라 코드 격리로는 과함.
- **GlobalActor**: 우리는 ImageCache 인스턴스 하나만 보호하면 충분. 글로벌 격리 도메인은 명시할 이유 없음.
- **actor**: 컴파일 타임에 격리 강제 + `await`로 멈춤 지점이 시각적으로 보임 + 메인 비점유.

**선택**: `actor`.

**언제 다른 게 더 자연스러운가**:
- 메인 스레드 강제가 자연스러운 UI-tightly-coupled 캐시 → `@MainActor`
- 여러 인스턴스를 같은 격리에 묶고 싶음 → `GlobalActor`
- 동기 + thread-safety 무시 가능한 단순 케이스 → 일반 class

> **주의 — actor reentrancy**: actor의 메서드는 `await` 지점에서 양보한다. 즉 `await URLSession.data(...)` 도중에 다른 호출자가 같은 메서드에 들어올 수 있다. 두 호출자가 같은 URL을 동시에 요청하면 둘 다 cache miss → 둘 다 다운로드.

---

### 2-3. 자료구조 — Dictionary / NSCache / 커스텀 LRU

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

- **Dictionary**: 무한 증가. 메모리 압박 시 안 비움 → OOM 위험. actor 안에 두면 race는 해결되지만 한도/정리 정책 직접 만들어야.
- **NSCache**: Foundation 표준. `totalCostLimit`로 byte 한도. 시스템 메모리 압박 시 자동 evict. Objective-C 클래스라 키/값을 `NSURL`/`NSData`로 캐스팅 필요(boilerplate).
- **커스텀 LRU**: 정확한 evict 시점/순서 제어 가능. 단 구현 비용.

**선택**: NSCache.

**기준에 비춰**:
- 메모리 압박 자동 대응 ← OS와 협조 가장 자연스러움
- byte 한도(`totalCostLimit = 100MB`) 한 줄로 끝
- 구현 비용 0
- `as NSURL` / `as NSData` 캐스팅은 두 줄 — 받아들일 만함

**언제 커스텀 LRU**: NSCache의 evict 정책이 우리 요구와 어긋날 때. 예: 큰 이미지가 너무 빨리 비워진다, evict 순서를 정확히 제어해야 한다 등.

---

### 2-4. NSCache의 cost 단위 — byte / 1 (count)

**옵션**

- `cost: data.count` (byte 한도)
- `cost: 1` (개수 한도)
- 무시(default = 0, `totalCostLimit` 의미 없어짐)

**판단**: byte. 이미지 크기 편차가 큼(70x70 프로필 30KB ↔ 2000x2000 사진 200KB). 개수 한도는 큰 이미지가 메모리를 잠식하는 케이스를 못 막음. byte로 잡으면 `totalCostLimit = 100 * 1024 * 1024`이 정확히 100MB 한도로 동작.

---

## 3. 결과 코드

위 결정들을 모은 결과:

```swift
import Foundation

public actor ImageCache {
    public static let shared = ImageCache()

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
            throw ImageCacheError.invalidResponse
        }

        memoryCache.setObject(data as NSData, forKey: url as NSURL, cost: data.count)
        return data
    }
}

public enum ImageCacheError: Error {
    case invalidResponse
}
```