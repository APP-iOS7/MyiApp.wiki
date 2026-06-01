# 이미지 캐싱 — 업로드 prime

## 배경

이슈 [#213](https://github.com/APP-iOS7/MyiApp/issues/213)에서 확인한 두 번째 비효율은 업로드 직후의 재다운로드였다.

지금까지의 캐시는 모두 이미지를 “받는” 경로에 붙어 있었다. 하지만 업로드 직후에는 이미 원본 `Data`를 갖고 있으므로, 같은 이미지를 다시 다운로드할 필요가 없다.

```
[기존]   사용자가 사진 업로드 -> Firebase Storage -> 다운로드 URL 수신
         -> 화면이 그 URL을 CachedAsyncImage로 다운로드 -> 표시
         (네트워크 왕복 = 업로드 시간 + 다운로드 시간)

[이후]   업로드 직후 받은 URL을 키로 원본 Data를 캐시에 미리 저장
         -> 화면 표시는 즉시 메모리/디스크 hit
```

업로드 시점에 가진 데이터를 캐시에 미리 넣어두면, 화면은 같은 URL을 요청하더라도 네트워크를 다시 타지 않는다.

## 목표

> "업로드 완료 직후 화면에 즉시 표시하고, 호출부는 바꾸지 않는다"

## 설계 결정

### prime 위치 — Feature / StorageClient

**옵션**

| 위치                                         | 장점                                                    | 단점                                              |
|----------------------------------------------|---------------------------------------------------------|---------------------------------------------------|
| Feature(BabyProfileFeature 등)에서 명시 호출 | 의도가 화면 코드에 드러남                               | 호출부마다 보일러플레이트가 생기고 누락될 수 있음 |
| StorageClient liveValue에서 자동 처리        | 호출부를 바꾸지 않아도 업로드 결과가 항상 캐시에 들어감 | prime 동작이 호출부에서 직접 보이지 않음          |

**판단 기준**

| 기준             | 의미                                                      |
|------------------|-----------------------------------------------------------|
| 호출부 변경 범위 | 기존 Feature 코드를 얼마나 건드리는가                     |
| 누락 가능성      | 업로드 호출부마다 같은 처리를 빠뜨리지 않을 수 있는가     |
| 책임 위치        | 업로드 결과 URL과 원본 Data를 동시에 아는 계층이 어디인가 |

**검토 흐름**

“업로드 직후 그 이미지가 화면에 뜬다”는 화면별 선택이라기보다 업로드 경로의 공통 기대 동작에 가깝다. Feature에서 매번 `URLDataCache.shared.store`를 호출하게 만들면 의도는 명확하지만, 호출부마다 같은 코드를 반복해야 하고 새 업로드 경로가 생길 때 누락될 수 있다.

반면 `StorageClient` liveValue는 업로드할 원본 `Data`와 업로드 후 받은 다운로드 URL을 모두 알고 있다. 이 계층에서 prime하면 호출부는 기존처럼 URL만 받으면 되고, “업로드 결과는 캐시에 들어간다”는 규칙을 한 곳에서 보장할 수 있다.

**선택**: `StorageClient` liveValue에서 자동으로 prime한다.

---

### 저장 API — 기존 `store(_:for:)` 재사용 / 새 prime API 추가

**옵션**

| 방식                        | 핵심                                  |
|-----------------------------|---------------------------------------|
| 기존 `store(_:for:)` 재사용 | 메모리/디스크 저장 로직을 그대로 사용 |
| `prime(_:for:)` 새로 추가   | 업로드 prime 의도를 API 이름에 드러냄 |

**검토 흐름**

[in-flight 중복 제거](이미지-캐싱-in-flight-중복-제거.md)에서 분리한 `store(_:for:)`는 “받은 데이터를 URL 키로 메모리와 디스크에 저장한다”는 동작이다. 업로드 prime도 필요한 동작이 정확히 같다.

별도 `prime(_:for:)`를 만들면 이름은 더 명확해지지만, 내부에서는 결국 `store(_:for:)`와 같은 일을 하게 된다. 지금 단계에서는 같은 저장 동작을 두 이름으로 나누기보다 기존 메서드를 외부에서도 호출할 수 있게 여는 편이 단순하다.

**선택**: `store(_:for:)`를 public으로 노출한다.

---

### 저장 입력 — Data 인자 / fileURL 재읽기

**옵션**

| 업로드 경로           | prime 방식                                          |
|-----------------------|-----------------------------------------------------|
| `putDataAsync(data:)` | 업로드 인자로 받은 `Data`를 그대로 저장             |
| `putFileAsync(from:)` | 업로드 성공 후 fileURL에서 `Data`를 한 번 읽어 저장 |

**검토 흐름**

`uploadDiaryPhoto`, `uploadBabyProfilePhoto`처럼 `Data`를 직접 받는 업로드 함수는 이미 원본 데이터를 갖고 있다. 업로드가 끝나고 다운로드 URL을 받은 뒤, 그 `Data`를 그대로 캐시에 저장하면 된다.

`uploadDiaryPhotoFile`은 메모리 효율을 위해 fileURL을 Firebase Storage에 직접 넘긴다. 이 경로는 메모리에 `Data`를 들고 있지 않으므로, prime하려면 업로드 성공 후 파일을 한 번 읽어야 한다.

**선택**: Data 업로드는 인자를 그대로 저장하고, fileURL 업로드는 성공 후 `Data(contentsOf:)`로 읽어 저장한다.

---

### prime 실패 처리 — throw / 조용히 넘김

**옵션**

| 방식                 | 핵심                                       |
|----------------------|--------------------------------------------|
| throw                | prime 실패를 업로드 실패처럼 호출부에 전달 |
| `try?`로 조용히 넘김 | 업로드 성공은 유지하고, 캐시 실패만 무시   |

**검토 흐름**

fileURL 경로에서 prime을 위해 파일을 다시 읽는 작업은 보조 작업이다. 이 읽기가 실패해도 업로드 자체는 이미 성공했고, 다운로드 URL도 정상적으로 받을 수 있다. 캐시를 못 채운 경우에는 다음 화면 표시 시 네트워크 다운로드로 회복할 수 있다.

여기서 throw하면 호출부는 “업로드는 성공했지만 에러가 난 상태”를 처리해야 한다. 사용자 경험상 더 중요한 것은 업로드 성공 여부이고, prime 실패는 캐시 최적화 실패에 가깝다.

**선택**: prime 실패는 `try?`로 조용히 넘긴다.

## 결과 코드

### `store(_:for:)` public 노출

```diff
- private func store(_ data: Data, for url: URL) {
+ public func store(_ data: Data, for url: URL) {
     URLDataMemoryCache.shared.store(data, for: url)
     writeToDisk(data, for: url)
 }
```

### Data 업로드 prime

`uploadDiaryPhoto`, `uploadBabyProfilePhoto`:

```swift
do {
    _ = try await reference.putDataAsync(data, metadata: metadata)
    let url = try await reference.downloadURL()
    await URLDataCache.shared.store(data, for: url)
    AppLogger.info("uploadDiaryPhoto done photoID=\(photoID)")
    return url
}
```

업로드 인자로 받은 `data`를 그대로 캐시에 저장한다.

### fileURL 업로드 prime

`uploadDiaryPhotoFile`은 메모리 효율을 위해 `fileURL`을 `putFileAsync`에 직접 넘긴다. prime을 하려면 업로드 성공 후 파일을 한 번 읽어야 한다.

```swift
do {
    _ = try await reference.putFileAsync(from: fileURL, metadata: metadata)
    let url = try await reference.downloadURL()
    if let data = try? Data(contentsOf: fileURL) {
        await URLDataCache.shared.store(data, for: url)
    }
    AppLogger.info("uploadDiaryPhotoFile done photoID=\(photoID)")
    return url
}
```