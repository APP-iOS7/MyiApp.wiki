# 이미지 캐싱 — CachedAsyncImage 뷰

> [메모리 전용 URLDataCache](이미지-캐싱-메모리-전용-ImageCache.md)를 먼저 만든 뒤, 그 byte 캐시를 SwiftUI 화면에서 쓰기 쉽게 감싸는 단계다.

## 배경

`URLDataCache.shared.data(for:)`는 **byte를 다루는 인프라**다. SwiftUI 화면에서 직접 호출하려면 `@State`, `.task`, `UIImage` 변환, phase 관리, URL nil 분기까지 매번 챙겨야 한다.

## 목표

> "기존 `AsyncImage(url:) { phase in ... }` 호출부를 식별자 한 줄만 바꾸면 끝나도록"

## 설계 결정

### 어댑터를 만들 것인가, 호출부에서 직접 호출인가?

**옵션**

| 방식                                                                           | 핵심        |
|--------------------------------------------------------------------------------|-------------|
| 호출부에서 직접 `await URLDataCache.shared.data(for:)` + `@State`로 phase 보관 | 어댑터 0개  |
| SwiftUI 어댑터 뷰 1개 만들어 호출부는 식별자만 치환                            | 신규 뷰 1개 |

**판단 기준**

| 기준                  | 의미                                                                       |
|-----------------------|----------------------------------------------------------------------------|
| 호출부 보일러플레이트 | 4곳 × `@State`/`.task`/`UIImage(data:)`/`Image(uiImage:)` 반복             |
| 마이그레이션 비용     | 기존 `AsyncImage` → 새 인터페이스로 바꾸는 노력                            |
| 재사용 / 일관성       | 같은 동작이 여러 군데 흩어지면 정책 변경 시 모든 호출부를 다시 손봐야 한다 |

**검토 흐름**

호출부에서 직접 처리하면 같은 보일러플레이트가 4곳에 흩어진다. 한 곳당 8~10줄만 잡아도 30~40줄이 반복된다. phase 처리 정책을 바꿀 때(예: 디코딩 실패 분기 추가)도 모든 호출부를 다시 손봐야 한다. 어댑터 1개로 빼면 정책 변경이 1곳에서 끝난다.

**선택**: SwiftUI 어댑터 뷰.

**언제 어댑터가 부적합한가**: 호출부가 1~2곳뿐이거나, 각 호출부가 phase 처리를 매우 다르게 하는 경우.

---

### API 형태 — `AsyncImagePhase` 재사용 vs 자체 enum

**옵션**

| 방식                                       | 핵심                      |
|--------------------------------------------|---------------------------|
| SwiftUI 표준 `AsyncImagePhase` 그대로 받기 | 호출부 switch 본문 그대로 |
| 자체 enum (`CachedImagePhase`) 정의        | API 통제권 우리에게       |

**판단 기준**

| 기준              | 의미                                                   |
|-------------------|--------------------------------------------------------|
| 마이그레이션 비용 | 호출부의 `switch phase {...}` 본문이 그대로 동작하는가 |
| API 친숙성        | SwiftUI 개발자가 처음 봐도 이해 가능한가               |
| 미래 확장         | `.loading(progress: Double)` 같은 케이스 추가 여지     |

**검토 흐름**

자체 enum을 만들면 API 통제권은 생기지만, 호출부의 `switch` case 매핑을 모두 바꿔야 한다. 4곳에서 4~5개 case 본문을 다시 손대는 셈이다. 반면 SwiftUI 표준 타입을 재사용하면 호출부에서 `AsyncImage`를 `CachedAsyncImage`로 바꾸는 정도로 끝난다. **마이그레이션 비용이 거의 없다**.

**선택**: `AsyncImagePhase` 재사용.

**언제 자체 enum이 필요한가**: phase에 우리만의 상태(progress, retry count, 캐시 hit 종류 등)가 필요할 때.

---

### lifecycle 메커니즘 — `.task` / `.onAppear` / `.onChange(of: url)`

**옵션**

| 방식                         | 핵심                                              |
|------------------------------|---------------------------------------------------|
| `.task(id: url)`             | Swift 동시성 표준. id 변경 시 자동 cancel/restart |
| `.onAppear { Task { ... } }` | UIKit 시절 패턴. cancel 직접                      |
| `.onChange(of: url)`         | URL 변경에만 반응. 첫 mount는 별도 처리           |

**판단 기준**

| 기준                | 의미                                                            |
|---------------------|-----------------------------------------------------------------|
| URL 변경 대응       | List 셀 재사용처럼 같은 뷰 인스턴스가 다른 URL로 다시 그려질 때 |
| cancel 자동성       | 뷰 disappear 시 진행 중 작업 자동 취소                          |
| Swift 동시성 정합성 | structured concurrency, cancellation propagation                |

**검토 흐름**

`.onAppear { Task { ... } }`는 뷰가 사라질 때 작업 취소를 직접 관리해야 한다. 그러려면 `@State`에 `Task`를 보관하고 `.onDisappear`에서 취소해야 해서 보일러플레이트가 늘어난다.

`.onChange(of: url)`은 URL 변경에는 반응하지만, 첫 mount 처리는 따로 만들어야 한다.

반면 `.task(id:)`는 한 modifier로 두 가지를 처리한다.
- `id`가 바뀌면 이전 task를 취소하고 새 task를 시작한다. List 셀 재사용 시나리오에서도 안전하다.
- 뷰가 사라지면 진행 중인 task도 자동으로 취소된다.

**선택**: `.task(id: url)`.

> **List 셀 재사용 시나리오의 race**: `.task { ... }` (id 없음)로 썼다면, URL이 바뀌어도 같은 task가 계속 살아있어 옛 URL의 이미지가 새 셀에 잠깐 보일 수 있다. `id:` 한 키워드가 이 race를 막는다.

---

### UIImage 변환 위치 — Cache 안 / 어댑터 안

**옵션**

| 방식                                                         | 메모리             | UIKit 의존               |
|--------------------------------------------------------------|--------------------|--------------------------|
| URLDataCache 안에서 디코딩된 `UIImage` 캐시                  | decoded pixel (큼) | Shared 모듈에 UIKit 의존 |
| 어댑터(CachedAsyncImage) 안에서 표시 시점에 `UIImage(data:)` | 캐시는 byte (작음) | Shared 깨끗              |

**판단 기준**

| 기준        | 의미                                              |
|-------------|---------------------------------------------------|
| 메모리 점유 | 압축 byte vs decoded pixel = `width × height × 4` |
| 모듈 의존성 | Shared가 UIKit을 끌어오는가                       |
| 디코딩 비용 | UIImage 변환을 매번 vs 한 번                      |
| 디스크 호환 | 디스크 영속화 시 byte 그대로 vs 재인코딩          |

**검토 흐름**

URLDataCache 안에서 `UIImage`를 캐시하면 메모리 사용량이 커진다. 1000x1000 이미지만 해도 decoded pixel 기준으로 약 4MB이고, 100개면 400MB까지 늘 수 있다. 게다가 Shared 모듈이 UIKit에 의존하게 되어 모듈 경계도 흐려진다.

어댑터 안에서 표시 시점에 디코딩하면 캐시는 byte로 가볍게 유지할 수 있고, Shared도 UIKit과 무관하게 남는다. 단점은 표시 시점마다 디코딩이 필요하다는 점이다. `UIImage(data:)`는 lazy decoding이라 실제로 그릴 때 main thread에서 디코딩될 수 있지만, 작은 이미지에서는 감수할 만하다.

**선택**: 어댑터 안에서 변환.

**언제 디코딩 캐시를 추가하나**: 큰 이미지(2000x2000+)를 표시할 때 프레임이 순간적으로 끊기면. `preparingForDisplay()` 또는 `[URL: UIImage]` 별도 메모리 캐시 추가.

## 결과 코드

```swift
import Shared
import SwiftUI

public struct CachedAsyncImage<Content: View>: View {
    private let url: URL?
    private let content: (AsyncImagePhase) -> Content

    @State private var phase: AsyncImagePhase = .empty

    public init(
        url: URL?,
        @ViewBuilder content: @escaping (AsyncImagePhase) -> Content
    ) {
        self.url = url
        self.content = content
    }

    public var body: some View {
        content(phase)
            .task(id: url) {
                await load()
            }
    }

    private func load() async {
        guard let url else {
            phase = .empty
            return
        }
        do {
            let data = try await URLDataCache.shared.data(for: url)
            guard let uiImage = UIImage(data: data) else {
                phase = .failure(ImageDecodingError.invalidData)
                return
            }
            phase = .success(Image(uiImage: uiImage))
        } catch {
            phase = .failure(error)
        }
    }
}

private enum ImageDecodingError: Error {
    case invalidData
}
```
