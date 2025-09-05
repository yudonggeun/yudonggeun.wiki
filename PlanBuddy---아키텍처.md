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

## 2. 순차 동기화 타임라인

```
[1] 사용자 변경 발생
 └─> SwiftData에 데이터 저장
 └─> 변경 로그(changeLog) 생성
      - timestamp + order
      - domain, operation, objectId, data
      - 상태: "pending"

[2] 로그 전송 대기
 └─> 5초 이내 동일 객체·필드 변경 발생 → 로그 병합
 └─> 변경 없으면 서버 전송 큐에 추가

[3] 서버 전송 시도
 └─> 온라인 상태: Firestore changeLogs 업로드
      - 성공 → 상태: "synced"
      - 실패 → 상태: "pending", 재시도 큐로 이동

[4] 네트워크 장애 대비
 └─> 재시도 큐에 있는 로그는 주기적으로 재전송
      - 재시도 간격: 지수 백오프(1m, 2m, 4m, 8m...)
      - 앱 재시작 시에도 로컬 저장소에서 재시도 큐 로드
 └─> N회 이상 실패 시 로컬 알림 or 백그라운드 재동기화 요청

[5] 다른 기기에서 동기화
 └─> 최초 접속시 Firestore changeLogs 조회
 └─> Firestore changeLogs 구독
 └─> lastSyncedTimestamp + lastSyncedOrder 이후 로그 Fetch
 └─> 순서대로 SwiftData 반영
 └─> 동기화 완료 후 metadata 갱신

[6] 전체 동기화 조건
 └─> 3개월 이상 미접속 or 데이터 불일치 감지
 └─> timeRecords, routines, statistics, labels 도메인별 전체 fetch
      - 1개월 단위 배치
      - 각 배치 완료 시 체크포인트 저장
 └─> 모든 데이터 수집 후 metadata 갱신

[7] 충돌 처리
 └─> 같은 객체·필드에 대해
      - timestamp + order 최신 값 우선
      - 필요 시 conflictResolutionHandler에서 맞춤 로직 실행
```

---

## 3. 동기화 과정 시각화


<img width="1568" height="736" alt="image" src="https://github.com/user-attachments/assets/f9aa2797-ec6b-4d0a-b709-e9867a4d9b1e" />
<img width="1823" height="801" alt="변경 로그 다운로드 시나리오" src="https://github.com/user-attachments/assets/7a04679b-c81f-4e51-985a-62fc8c9ba45b" />
<img width="837" height="725" alt="스냅샷 동기화 상태 정보 갱신" src="https://github.com/user-attachments/assets/5e742d76-9b2e-442b-b7e4-b77f500af101" />
<img width="1531" height="912" alt="스냅샷 동기화 절차" src="https://github.com/user-attachments/assets/215ea8ac-4cb2-4f06-bdeb-adc41b096573" />
---

## 4. 재처리 시나리오 예시

**네트워크 장애**

* `pendingLogs` 컬렉션(로컬 SwiftData)에서 상태 `"pending"`인 로그 목록 유지.
* 앱 실행 시 또는 주기적 타이머로 재전송 시도.
* 3회 연속 실패 시, `fullResyncRequired = true` 플래그 설정.

**다중 기기 충돌**

* 로그의 `timestamp`, `order`로 정렬.
* 충돌 발생 시:

  * **동일 필드**: 최신 로그 덮어쓰기.
  * **다른 필드**: 병합 후 저장.

---

## 5. Firestore 연동 시 고려사항

* changeLogs 컬렉션은 `timestamp`, `order` 필드로 복합 인덱스 생성.
* 전체 동기화용 도메인 컬렉션은 `createdAt` 또는 `updatedAt` 필드로 배치 쿼리.
* 읽기 비용 절감을 위해 changeLogs 보관 주기(예: 90일) 이후 purge.

---

