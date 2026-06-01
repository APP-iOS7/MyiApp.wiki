# 이미지 캐싱 — 디스크 용량 LRU 관리

## 배경

디스크 캐시는 앱을 다시 켜도 남는다는 장점이 있지만, 그대로 두면 계속 쌓인다. 사용자가 사진을 많이 보면 캐시 디렉토리가 GB 단위로 커질 수 있다.

## 목표

> "디스크 캐시가 500MB를 넘으면 마지막 접근이 오래된 항목부터 삭제해 350MB까지 줄인다"

## 설계 결정

### 정리 시점 — 매 write / scenePhase / 주기 / 앱 시작

**옵션**

| 방식                           | 장점                                                     | 단점                                                             |
|--------------------------------|----------------------------------------------------------|------------------------------------------------------------------|
| 매 write 직후 검사             | 단순하고 정확함                                          | write마다 파일 목록을 훑어야 하고, write 흐름과 정리 책임이 섞임 |
| **scenePhase background 진입** | 사용자 반응 중에는 영향을 주지 않음, write 흐름이 깨끗함 | 한 세션 안에서 background로 가지 않으면 정리되지 않음            |
| 일정 주기 백그라운드 task      | write 흐름에 비용이 붙지 않음                            | 추가 인프라 (타이머/BG task), 한도 잠깐 초과                     |
| 앱 시작 시 한 번               | 단순                                                     | 한 세션 안에서는 계속 커질 수 있음                               |

**판단 기준**

| 기준                      | 의미                                                          |
|---------------------------|---------------------------------------------------------------|
| 책임 분리                 | "사용자가 보는 작업" 흐름과 "정리" 책임이 섞이는가            |
| 한 세션 내 한도 초과 위험 | 사용자가 한 번도 background로 가지 않으면 계속 커질 수 있는가 |
| 인프라 비용               | scenePhase hook / 타이머 / BG task 등 추가 코드               |

**검토 흐름**

매 write 정책은 단순하지만, 사용자가 새 사진을 보는 흐름 안에 디스크 정리 책임이 끼어든다. write 비용 자체가 아주 크지는 않더라도, 이미지 저장과 캐시 정리가 한 경로에 섞이는 점이 어색하다.

scenePhase background 훅은 Kingfisher나 SDWebImage 같은 이미지 캐시 라이브러리에서 흔히 쓰는 방향과도 맞다. 사용자가 앱을 떠나는 시점에 정리하므로 화면 반응성에 영향을 주지 않고, 인프라 비용도 SwiftUI App에 `@Environment(\.scenePhase)`와 `.onChange` 한 블록을 추가하는 정도다.

한 세션 내내 background로 가지 않는 시나리오는 우리 앱에서는 가능성이 낮다. 사용자가 앱을 한 번도 백그라운드로 보내지 않은 채 사진을 GB 단위로 보는 상황은 비현실적이고, 이미지 write 빈도도 높지 않다.

**선택**: scenePhase background 훅.

---

## 결과 코드

```swift
private let diskSizeLimit: Int = 500 * 1024 * 1024
private let diskSizeTarget: Int = 350 * 1024 * 1024

public func trimDisk() {
    let entries = collectDiskEntries()
    let totalSize = entries.reduce(0) { $0 + $1.size }
    guard totalSize > diskSizeLimit else { return }

    evictOldest(from: entries, until: totalSize - diskSizeTarget)
}

struct DiskEntry {
    let url: URL
    let size: Int
    let accessed: Date
}

private func collectDiskEntries() -> [DiskEntry] {
    let resourceKeys: Set<URLResourceKey> = [.fileSizeKey, .contentAccessDateKey]
    guard let enumerator = FileManager.default.enumerator(
        at: diskDirectory,
        includingPropertiesForKeys: Array(resourceKeys),
        options: [.skipsHiddenFiles, .skipsPackageDescendants, .skipsSubdirectoryDescendants]
    )
    else {
        return []
    }

    var entries: [DiskEntry] = []
    for case let fileURL as URL in enumerator {
        guard let values = try? fileURL.resourceValues(forKeys: resourceKeys),
              let size = values.fileSize,
              let accessed = values.contentAccessDate
        else { continue }

        entries.append(DiskEntry(url: fileURL, size: size, accessed: accessed))
    }
    return entries
}

private func evictOldest(from entries: [DiskEntry], until bytesToDelete: Int) {
    let oldestFirst = entries.sorted { $0.accessed < $1.accessed }
    var remaining = bytesToDelete
    for entry in oldestFirst {
        if remaining <= 0 { break }
        try? FileManager.default.removeItem(at: entry.url)
        remaining -= entry.size
    }
}
```

App entry에서 scenePhase hook을 연결한다.

```swift
@main
struct MyIApp: App {
    @Environment(\.scenePhase) private var scenePhase
    // ...

    var body: some Scene {
        WindowGroup { /* ... */ }
            .onChange(of: scenePhase) { _, newPhase in
                if newPhase == .background {
                    Task { await URLDataCache.shared.trimDisk() }
                }
            }
    }
}
```
