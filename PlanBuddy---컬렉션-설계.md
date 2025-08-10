## Firestore 컬렉션 구조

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
