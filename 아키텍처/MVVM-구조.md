# MVVM 구조

MyiApp은 **MVVM (Model-View-ViewModel)** 패턴을 사용합니다.

## 계층 구조

```
┌─────────────────────────────────────────────────────────┐
│  View (SwiftUI)                                          │
│  - UI 렌더링, 사용자 입력 처리                            │
│  - @StateObject / @ObservedObject로 ViewModel 바인딩     │
└─────────────────────┬───────────────────────────────────┘
                      │
                      ▼
┌─────────────────────────────────────────────────────────┐
│  ViewModel                                              │
│  - @Published로 View에 노출할 상태 관리                   │
│  - Service 호출, 비즈니스 로직 조합                       │
└─────────────────────┬───────────────────────────────────┘
                      │
                      ▼
┌─────────────────────────────────────────────────────────┐
│  Service / Manager                                      │
│  - AuthService, DatabaseService, CaregiverManager       │
│  - CryAnalyzer, AudioEngineService                       │
└─────────────────────┬───────────────────────────────────┘
                      │
                      ▼
┌─────────────────────────────────────────────────────────┐
│  Model                                                  │
│  - Baby, Record, Note, VoiceRecord, Caregiver            │
└─────────────────────────────────────────────────────────┘
```

## 데이터 바인딩

- View: `@StateObject` 또는 `@ObservedObject`로 ViewModel 바인딩
- ViewModel: `@Published` 프로퍼티로 상태 변경 시 View 자동 갱신
- Service: `ObservableObject` 싱글톤 (예: `AuthService.shared`, `CaregiverManager.shared`)

## 예시: HomeView

```swift
// View
struct HomeView: View {
    @StateObject var viewModel = HomeViewModel()
    @ObservedObject var caregiverManager = CaregiverManager.shared

    var body: some View {
        // viewModel.records, caregiverManager.selectedBaby 등 사용
    }
}

// ViewModel
class HomeViewModel: ObservableObject {
    @Published var records: [Record] = []
    // CaregiverManager.shared.records 구독
}
```

## 주요 싱글톤

| Service | 용도 |
|---------|------|
| `AuthService.shared` | 로그인 상태, 인증 |
| `DatabaseService.shared` | Firestore 접근, hasBabyInfo |
| `CaregiverManager.shared` | babies, selectedBaby, records, notes, voiceRecords |
