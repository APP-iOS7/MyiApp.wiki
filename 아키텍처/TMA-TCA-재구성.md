# TMA + TCA 재구성 계획

MyiApp을 Tuist TMA(모듈형 아키텍처) + TCA(The Composable Architecture)로 처음부터 재구성합니다. 최소 범위(App + Core + 1~2 Feature)로 구조를 검증한 뒤 점진적으로 확장합니다.

## 아키텍처 개요

```mermaid
flowchart TB
    subgraph App [App Target]
        AppEntry[MyiApp App]
    end
    
    subgraph Features [Feature Modules]
        Auth[AuthFeature]
        Home[HomeFeature]
    end
    
    subgraph Core [Core/Shared]
        CoreInterface[CoreInterface]
        CoreSource[Core]
    end
    
    AppEntry --> Auth
    AppEntry --> Home
    Auth --> CoreInterface
    Home --> CoreInterface
    CoreSource --> CoreInterface
```

- **TMA**: Feature별 5개 타겟 (Source, Interface, Tests, Testing, Example)
- **TCA**: Reducer + State + Action + Effect 패턴으로 상태 관리

---

## 1. Tuist 프로젝트 구조

### 디렉터리 레이아웃

```
MyiApp/
├── Tuist.swift
├── Tuist/
│   ├── Package.swift          # SPM 의존성 (TCA, Firebase 등)
│   └── ProjectDescriptionHelpers/
├── Projects/
│   ├── App/
│   │   └── Project.swift      # 메인 앱 타겟
│   ├── Core/
│   │   └── Project.swift      # 공통 모델, 서비스
│   ├── AuthFeature/
│   │   └── Project.swift      # 로그인/회원가입
│   └── HomeFeature/
│       └── Project.swift      # 홈/Record 타임라인 (검증용)
└── Workspace.swift
```

### TMA 모듈 타겟 구성 (예: AuthFeature)

| 타겟 | 의존성 | 역할 |
|------|--------|------|
| AuthFeature | AuthFeatureInterface, TCA | 소스 코드, Reducer, View |
| AuthFeatureInterface | CoreInterface | Public API, 모델 |
| AuthFeatureTests | AuthFeature, AuthFeatureTesting | 단위/통합 테스트 |
| AuthFeatureTesting | AuthFeatureInterface | Mock, 테스트 데이터 |
| AuthFeatureExample | AuthFeatureTesting, AuthFeature | 독립 실행 예제 앱 |

### 핵심 파일

- **Tuist.swift**: 기존 유지, `Tuist/Package.swift`로 SPM 의존성 이전
- **Workspace.swift**: `Projects/` 하위 프로젝트 그룹
- **Projects/App/Project.swift**: App 타겟, Feature 모듈 의존
- **Projects/Core/Project.swift**: Core, CoreInterface (Baby, Record, Firestore 클라이언트 등)
- **Projects/AuthFeature/Project.swift**, **Projects/HomeFeature/Project.swift**: TMA 5타겟 정의

---

## 2. Core 모듈

### CoreInterface

- `Baby`, `Caregiver`, `Record`, `TitleCategory`, `Note`, `NoteCategory` (기존 Models 참고)
- 프로토콜: `AuthClient`, `DatabaseClient`, `CaregiverClient` (TCA Effect에서 주입)

### Core (구현)

- Firebase Auth, Firestore 연동 (기존 AuthService, DatabaseService 로직 이식)
- `CaregiverManager` 구독 로직 → TCA Effect/Stream으로 변환

---

## 3. TCA Feature 구조 (AuthFeature 예시)

### Reducer 구조

```swift
// AuthFeature/Sources/LoginReducer.swift
@Reducer
struct LoginReducer {
    @ObservableState
    struct State {
        var isLoading = false
        var error: String?
    }
    
    enum Action {
        case googleSignInTapped
        case appleSignInTapped
        case loginResponse(Result<User, Error>)
    }
    
    @Dependency(\.authClient) var authClient
    
    var body: some ReducerOf<Self> {
        Reduce { state, action in
            switch action {
            case .googleSignInTapped:
                state.isLoading = true
                return .run { send in
                    await send(.loginResponse(await authClient.googleSignIn()))
                }
            // ...
            }
        }
    }
}
```

### 의존성 주입

- `@Dependency`로 `AuthClient`, `DatabaseClient` 등 주입
- Core 모듈의 Live 구현을 App 진입점에서 등록

---

## 4. App 타겟

- `@main` 진입점, `AppDelegate` (Firebase, Google Sign-In URL handling)
- `AppFeature` Reducer: `loading` | `login` | `register` | `content` 상태 (기존 MyiApp.swift 흐름)
- `ContentView`: 탭바, `AuthFeature`, `HomeFeature` 등 Feature 뷰 조합

---

## 5. 의존성 (Tuist/Package.swift)

| 패키지 | 용도 |
|--------|------|
| pointfreeco/swift-composable-architecture | TCA |
| firebase-ios-sdk | Auth, Firestore |
| GoogleSignIn-iOS | Google 로그인 |
| Kingfisher | 이미지 (필요 시) |

---

## 6. 구현 순서 (최소 범위)

1. **Tuist 구조 생성**: `Workspace.swift`, `Projects/App`, `Projects/Core`, `Tuist/Package.swift`
2. **Core 모듈**: CoreInterface (모델, 프로토콜), Core (Firebase, Auth, DB)
3. **AuthFeature**: TMA 5타겟, TCA LoginReducer, LogInView
4. **HomeFeature**: TMA 5타겟, TCA HomeReducer, HomeView (Record 타임라인 스켈레톤)
5. **App 통합**: AppFeature Reducer, ContentView, 의존성 등록
6. **검증**: `tuist generate`, 빌드, 로그인 → 홈 플로우 동작 확인

---

## 7. 기존 코드 처리

- **도메인 모델**: Record, Note, Baby 등은 CoreInterface로 이식
- **서비스 로직**: AuthService, DatabaseService, CaregiverManager → 프로토콜 + Live 구현으로 분리, TCA Effect에서 호출
- **View/ViewModel**: TCA Reducer + View로 재작성 (참고만 하고 새로 구현)

---

## 8. 이후 확장 (Phase 2)

- NoteFeature, VoiceRecordFeature, StatisticFeature, SettingsFeature 순으로 추가
- 각 Feature는 CoreInterface 또는 다른 FeatureInterface에만 의존

---

## 참고

- [앱 상태 흐름](앱-상태-흐름) - 현재 화면 전환
- [인증 흐름](인증-흐름) - 로그인
- [Tuist TMA 가이드](https://docs.tuist.dev/en/guides/features/projects/tma-architecture)
- [The Composable Architecture](https://github.com/pointfreeco/swift-composable-architecture)
