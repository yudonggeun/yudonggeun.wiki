## 1. 아키텍처 다이어그램

```
┌─────────────────────────┐
│         iOS App          │
│  (SwiftUI + SwiftData)   │
│                         │
│ ┌─────────────────────┐ │
│ │  UI Layer            │ │
│ │  (사용자 인터페이스) │ │
│ └─────────┬───────────┘ │
│           │              │
│ ┌─────────▼───────────┐ │
│ │  Local Data Store   │ │
│ │  (SwiftData)        │ │
│ └─────────┬───────────┘ │
│           │              │
│ ┌─────────▼───────────┐ │
│ │ Change Log Manager  │ │
│ │  - 로그 생성/압축     │ │
│ │  - 서버 전송 큐       │ │
│ └─────────┬───────────┘ │
│           │(온라인 시)   │
└───────────┼──────────────┘
            │
            ▼
┌──────────────────────────┐
│       Firebase Cloud      │
│ ┌──────────────────────┐ │
│ │ Firestore            │ │
│ │ - changeLogs         │ │
│ │ - timeRecords        │ │
│ │ - routines           │ │
│ │ - statistics         │ │
│ │ - labels             │ │
│ └───────────┬──────────┘ │
│             │              │
│   ┌─────────▼─────────┐   │
│   │ Cloud Functions   │   │
│   │ - 데이터 정합성    │   │
│   │ - 백업/리플리케이션│   │
│   └───────────────────┘   │
└───────────────────────────┘
            │
            ▼
     ┌───────────────┐
     │ Firestore SDK │
     │ 실시간 Listener│
     │ & 동기화       │
     └───────────────┘
```

**흐름 요약**

1. iOS에서 데이터 변경 시 SwiftData에 저장 + 변경 로그 생성.
2. 변경 로그는 Change Log Manager에서 압축 후 서버 전송 큐에 저장.
3. 온라인 상태가 되면 Firestore `changeLogs` 컬렉션에 업로드.
4. 다른 기기는 마지막 동기화 시점 이후의 `changeLogs`를 구독하여 SwiftData 업데이트.
5. 오래된 기기는 전체 동기화를 위해 도메인별 데이터(`timeRecords`, `routines`, `statistics`, `labels`)를 batch로 가져옴.
6. Cloud Functions는 데이터 백업, 정합성 검사, 로그 정리 등을 담당.

---

## 2. Firestore 컬렉션 구조 예시

```
/users/{userId}
    ├── metadata
    │     ├── lastSyncedTimestamp: number
    │     ├── lastSyncedOrder: number
    │     └── joinedAt: timestamp
    │
    ├── changeLogs/{logId}
    │     ├── timestamp: number
    │     ├── order: number
    │     ├── domain: "timeRecord" | "routine" | "statistic" | "label"
    │     ├── operation: "create" | "update" | "delete"
    │     ├── objectId: string
    │     └── data: map (변경된 필드 또는 전체 객체)
    │
    ├── timeRecords/{recordId}
    │     ├── title: string
    │     ├── startTime: timestamp
    │     ├── endTime: timestamp
    │     ├── labelIds: [string]
    │     ├── description: string
    │     └── createdAt: timestamp
    │
    ├── routines/{routineId}
    │     ├── title: string
    │     ├── subRoutines: [
    │     │     { title: string, duration: number, labelIds: [string], alarmOn: bool, autoEnd: bool }
    │     │ ]
    │     └── createdAt: timestamp
    │
    ├── statistics/{statisticId}
    │     ├── labelId: string
    │     ├── totalTime: number
    │     ├── type: "plan" | "record"
    │     └── date: timestamp
    │
    └── labels/{labelId}
          ├── name: string
          ├── color: string
          └── createdAt: timestamp
```

**설명**

* **changeLogs**: 모든 증분 동기화의 핵심. 순차적으로 쌓이며, 각 기기는 마지막 동기화 위치 이후의 로그를 가져감.
* **timeRecords / routines / statistics / labels**: 전체 동기화 시 사용. 실제 데이터 백업 저장소.
* **metadata**: 동기화 상태 관리. `lastSyncedTimestamp`와 `lastSyncedOrder`로 위치 기록.