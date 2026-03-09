# Firebase 데이터 모델

Firestore 컬렉션 구조와 데이터 흐름을 설명합니다.

## 컬렉션 구조

```
┌─────────────────────────────────────────────────────────────┐
│  users (컬렉션)                                              │
│  - document ID: Firebase Auth UID                            │
│  - babies: [DocumentReference] → babies 컬렉션               │
│  - lastSelectedBabyId: String                                │
│  - name, email, imageUrl, provider                           │
└─────────────────────────────────────────────────────────────┘
                      │
                      │ babies 배열 참조
                      ▼
┌─────────────────────────────────────────────────────────────┐
│  babies (컬렉션)                                             │
│  - document ID: Baby.id (UUID)                               │
│  - name, birth_date, gender, height, weight, blood_type      │
│  - photoURL, mainCaregiver                                   │
│  - caregivers: [DocumentReference] → users 컬렉션            │
│  └── records (서브컬렉션)                                    │
│  └── notes (서브컬렉션)                                      │
│  └── voiceRecords (서브컬렉션)                               │
└─────────────────────────────────────────────────────────────┘
```

## 데이터 관계

- **users ↔ babies**: 다대다 (한 사용자는 여러 아기, 한 아기는 여러 보호자)
- **mainCaregiver**: 아기의 주 보호자 UID (회원 탈퇴 시 데이터 삭제 권한 결정)

## 서브컬렉션

### babies/{babyId}/records

| 필드 | 타입 | 설명 |
|------|------|------|
| id | UUID | Record 식별자 |
| createdAt | Date | 생성 시각 |
| title | String | TitleCategory rawValue |
| mlAmount | Int? | 분유/이유식/유축수유 양 (ml) |
| breastfeedingLeftMinutes | Int? | 모유 좌측 시간 |
| breastfeedingRightMinutes | Int? | 모유 우측 시간 |
| sleepStart, sleepEnd | Date? | 수면 시간 |
| height, weight | Double? | 키/몸무게 |
| temperature | Double? | 체온 |
| content | String? | 텍스트 내용 |

### babies/{babyId}/notes

| 필드 | 타입 | 설명 |
|------|------|------|
| id | UUID | Note 식별자 |
| title | String | 제목 |
| description | String | 내용 |
| date | Date | 일정/일지 날짜 |
| category | String | "일지" / "일정" |
| imageURLs | [String] | 이미지 URL 배열 |
| notificationEnabled | Bool? | 알림 여부 |
| notificationTime | Date? | 알림 시각 |
| createdAt | Date | 생성 시각 |

### babies/{babyId}/voiceRecords

| 필드 | 타입 | 설명 |
|------|------|------|
| id | UUID | VoiceRecord 식별자 |
| createdAt | Date | 생성 시각 |
| recordReference | String | Storage 참조 |
| firstLabel | String | EmotionType |
| firstLabelConfidence | Double | 1순위 신뢰도 |
| secondLabel | String | EmotionType |
| secondLabelConfidence | Double | 2순위 신뢰도 |

## 주요 서비스 역할

| 서비스 | 역할 |
|--------|------|
| **DatabaseService** | users CRUD, babies 저장, 프로필/이미지 업로드 |
| **CaregiverManager** | records/notes/voiceRecords 실시간 구독 (snapshotPublisher), 아기 선택/등록/삭제 |
