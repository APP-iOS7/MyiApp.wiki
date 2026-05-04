# 이미지 캐싱 — 업로드 prime

> [in-flight 중복 제거](이미지-캐싱-in-flight-중복-제거.md) 선행. 받기 측 캐싱이 다 깔린 위에 보내기 → 받기 연결을 추가한다.

## 배경 — 이슈 #213의 두 번째 비효율

기존 캐싱은 모두 "받기" 측이었다. 이 문서는 "보내기 → 받기" 연결을 매끄럽게.

```
[기존]   사용자가 사진 업로드 → Firebase Storage → 다운로드 URL 수신
         → 화면이 그 URL을 CachedAsyncImage로 다운로드 → 표시
         (네트워크 왕복 = 업로드 시간 + 다운로드 시간)

[이후]   업로드 직후 받은 URL을 키로 원본 Data를 캐시에 미리 저장
         → 화면 표시는 즉시 메모리/디스크 hit (네트워크 0회)
```

업로드 시점에 원본 `Data`를 이미 갖고 있는데도 한 번 더 네트워크 왕복하던 게 사라진다.

## 목표

> "업로드 완료 직후 화면에 즉시 표시. 호출부 변경 0."

호출부(BabyProfileFeature, DiaryEditorFeature 등) 코드는 단 한 글자도 안 바꾼다. `StorageClient` liveValue 안에서 자동 prime.

## 결과물

수정 2개 파일:
- `Shared/Cache/URLDataCache.swift` — `store` 메서드 public 노출 (1글자)
- `Clients/StorageClientLive/StorageClient+Live.swift` — 3개 업로드 클로저에 prime 추가 (각 1~3줄)

## 핵심 변경

### 1) URLDataCache.store를 public으로

[in-flight 중복 제거](이미지-캐싱-in-flight-중복-제거.md)에서 dedup용으로 만든 `store(_:for:)`가 정확히 prime이 필요한 동작과 같다. 외부에서도 호출할 수 있게 노출만.

```diff
-private func store(_ data: Data, for url: URL) {
+public func store(_ data: Data, for url: URL) {
     URLDataMemoryCache.shared.store(data, for: url)
     writeToDisk(data, for: url)
 }
```

> dedup 단계에서 분리해둔 메서드 시그니처가 그대로 prime API와 일치 — 우연이 아니라 처음부터 그렇게 설계했다 (초기 plan에서 "store(_:for:)는 업로드 prime 용도"로 명시).

### 2) Data 받는 클로저 — 인자 그대로 prime

`uploadDiaryPhoto`, `uploadBabyProfilePhoto`:

```swift
do {
    _ = try await reference.putDataAsync(data, metadata: metadata)
    let url = try await reference.downloadURL()
    await URLDataCache.shared.store(data, for: url)   // ← 추가
    AppLogger.info("uploadDiaryPhoto done photoID=\(photoID)")
    return url
}
```

업로드 인자로 받은 `data`를 그대로 캐시에 저장한다. 가장 깔끔한 경우.

### 3) 파일 경로 클로저 — Data를 한 번 읽어 prime

`uploadDiaryPhotoFile`은 메모리 효율을 위해 fileURL→putFileAsync 흐름을 쓴다. prime을 하려면 Data를 한 번 읽어야 한다.

```swift
do {
    _ = try await reference.putFileAsync(from: fileURL, metadata: metadata)
    let url = try await reference.downloadURL()
    if let data = try? Data(contentsOf: fileURL) {  // ← 추가
        await URLDataCache.shared.store(data, for: url)
    }
    AppLogger.info("uploadDiaryPhotoFile done photoID=\(photoID)")
    return url
}
```

`try?`로 silent ignore — 업로드 자체는 이미 성공했고, 캐시 prime 실패는 다음 다운로드로 회복 가능하다. throw하면 호출부가 "업로드는 됐는데 에러는 났다"는 모호한 상태를 처리해야 해서 오히려 더 나쁘다.

## 설계 결정 짚기

### 왜 Feature가 아니라 StorageClient에서 prime하나?

| 위치 | 장단점 |
|---|---|
| Feature(BabyProfileFeature 등)에서 명시 호출 | 의도가 더 명확. 단점: 호출부마다 보일러플레이트, 누락 위험 |
| **StorageClient liveValue에서 자동** (선택) | 호출부 변경 0. "업로드 = 캐시 채움"이라는 불변 보장. 단점: 비명시적 |

→ "업로드 직후 그 이미지가 화면에 뜬다"는 사실상 **불변(invariant)**이므로, 호출부가 매번 신경 쓰는 것보다 Storage 레이어에서 보장하는 게 자연스럽다.

### 왜 호출부 변경이 정말 0인가?

`StorageClient.uploadXxx`의 시그니처는 그대로 (`async throws -> URL`). prime은 클로저 **내부**에서 일어나고 외부 약속은 바뀌지 않는다. Domain의 `StorageClient` struct도 수정 없음 (Clients의 liveValue만 수정).

### 모듈 의존성 — Clients가 Shared에 의존?

이미 의존하고 있다. `import Shared`도 이미 있다 (AppLogger 사용). 추가 import / Project.swift 수정 모두 없다.

## 동작 검증 시나리오

| # | 동작 | 확인 포인트 |
|---|---|---|
| 1 | 더 보기 → 아기 프로필 → **새 사진** 등록 | 업로드 진행 |
| 2 | 업로드 완료 직후 화면 | **즉시 새 사진 표시** ← prime hit. 다운로드 지연 없음 |
| 3 | Home 탭으로 이동 | 같은 새 URL이라 즉시 표시 (메모리 hit) |
| 4 | 일지 사진 첨부 후 목록 | 업로드 완료 직후 썸네일 즉시 표시 |
