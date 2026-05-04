# 이미지 캐싱 — 디스크 용량 LRU 관리

> [디스크 영속화](이미지-캐싱-디스크-영속화.md) 선행. 영속화는 됐지만 한도 없음 → 무한 증가 방지.

## 배경

사용자가 사진을 많이 보면 디스크가 GB 단위로 쌓일 수 있음.

## 목표

> "디스크 캐시가 500MB를 넘으면 마지막 read가 오래된 항목부터 자동 삭제, 350MB까지 줄인다"

## 설계 결정

### 정리 시점 — 매 write / scenePhase / 주기 / 앱 시작

**옵션**

| 방식                           | 장점                                         | 단점                                               |
|--------------------------------|----------------------------------------------|----------------------------------------------------|
| 매 write 직후 검사             | 단순, 정확                                   | write마다 enumerate. write 흐름과 정리 책임이 섞임 |
| **scenePhase background 진입** | 사용자 반응 시점에 0 영향, write 흐름이 깨끗 | 한 세션 내 background 안 가면 정리 안 됨           |
| 일정 주기 백그라운드 task      | write 비용 0                                 | 추가 인프라 (타이머/BG task), 한도 잠깐 초과       |
| 앱 시작 시 한 번               | 단순                                         | 한 세션 내 무한 증가 가능                          |

**판단 기준**

| 기준                      | 의미                                                |
|---------------------------|-----------------------------------------------------|
| 책임 분리                 | "사용자가 보는 작업" 흐름과 "정리" 책임이 섞이는가  |
| 한 세션 내 한도 초과 위험 | 사용자가 한 번도 background 안 가면 무한 증가하는가 |
| 인프라 비용               | scenePhase hook / 타이머 / BG task 등 추가 코드     |

**검토 흐름**

매 write 정책은 단순하지만 "사용자가 새 사진을 보는 흐름" 안에 "디스크 정리" 책임이 끼어드는 모양새. write 비용 자체는 낮아 동작은 문제없지만 의미적으로 어색하다.

scenePhase background 훅은 OSS 패턴(Kingfisher, SDWebImage)과 일치. 사용자가 앱을 떠난 시점에 정리 → 반응 영향 0. 인프라 비용은 SwiftUI App에 `@Environment(\.scenePhase)` + `.onChange` 한 블록.

한 세션 내내 background로 가지 않는 시나리오는 우리 환경에선 거의 없다 — 사용자가 한 번도 앱을 백그라운드로 보내지 않은 채 사진을 GB 단위로 보는 상황은 비현실적이다. write 빈도도 낮다.

**선택**: scenePhase background 훅.

**언제 매 write가 더 자연스러운가**: write 빈도가 낮고 인프라 추가 부담을 피하고 싶은 단독 모듈. lifecycle hook을 잡을 entry point가 없는 라이브러리 코드.

**언제 조합이 필요한가**: write 빈도가 높거나 한 세션 길이가 매우 긴 환경 (예: 키오스크). scenePhase + write threshold 조합.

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

App entry에서 scenePhase hook:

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
