## 1. 요구사항 정리

**기능 요구사항**

1. **변경 사항 기록 및 반영**

   * 로컬(SwiftData)에 변경 로그 저장.
   * 변경 로그를 서버(Firestore)에 전송.
   * 서버 데이터와 로컬 데이터 양방향 동기화.
2. **변경 로그 기반의 증분 동기화**

   * 각 기기는 마지막 동기화 위치(타임스탬프 + order) 저장.
   * 동기화 시 해당 지점 이후 로그만 반영.
3. **오래된 기기의 전체 동기화**

   * 3개월 이상 미접속 시 전체 데이터 재동기화.
   * 최근 시점부터 1개월 단위로 과거로 내려가며 동기화.
4. **다중 기기 동기화**

   * 한 기기에서 변경 시 다른 기기에 전파.
   * 실시간 반영 가능 시 실시간, 그렇지 않으면 주기적 pull.
5. **로그 압축**

   * 동일 객체·동일 필드에 대한 반복 변경 시 병합.
   * delete가 있으면 해당 객체의 create/update 로그 무효화.
6. **데이터 이중 저장**

   * 로컬과 서버에 동일한 데이터 보관.
   * 백업 및 장애 복구 대비.
7. **데이터 구조 동기화**

   * 시간 기록, 루틴(+하위 루틴), 통계, 라벨, 정보, 변경 로그.

---

## 2. 제약사항

**기술적 제약**

* SwiftData는 로컬에서만 동작, 네트워크 연결 필요 없음.
* Firestore는 실시간 listener 제공하지만, 대량 동기화 시 쿼리 비용 발생.
* Firestore는 범위 쿼리 시 문서 수만큼 요금 청구.
* Firestore 쿼리는 인덱스 제약이 있어 복잡한 조건 검색 어려움.

**운영 제약**

* 네트워크 불안정 환경 고려 (오프라인 모드 필수).
* 다중 기기 간 충돌 해결 로직 필요.
* 기기 시간이 틀린 경우 타임스탬프 정합성 문제 발생 가능.
* Firestore 읽기/쓰기 횟수 최소화 필요 (비용 절감).

---

## 3. 동기화 전략 구체화

1. **로그 수집**

   * 로컬에서 변경 발생 → SwiftData 변경 로그 작성.
   * 로그 항목: `timestamp`, `order`, `domain`, `objectId`, `operationType`, `data`.
   * 변경 중(예: 5초 이내 추가 변경)에는 서버 전송 지연.

2. **로그 압축**

   * 같은 객체의 동일 필드 변경은 병합.
   * Create + Update → Create 병합.
   * Delete → 기존 Create/Update 무효화.

3. **서버 전송**

   * 압축된 로그를 Firestore `changeLogs` 컬렉션에 업로드.
   * 업로드 시 타임스탬프 + order 기반으로 저장.

4. **로그 수신**

   * 다른 기기는 마지막 동기화 위치 이후 로그를 쿼리.
   * 순서대로 로컬 SwiftData 반영.
   * 반영 완료 시 `lastSyncedTimestamp`, `lastSyncedOrder` 갱신.

5. **전체 동기화 (3개월 이상 미접속 기기)**

   * 최근 시점부터 1개월 단위로 pull.
   * 백그라운드에서 점진적으로 과거 데이터까지 다운로드.
   * 각 배치 완료 시 체크포인트 저장.

---

## 4. 동기화 과정 시각화

<img alt="image" style="max-height:500px;width:100%; height:auto; display:block;" src="https://github.com/user-attachments/assets/f9aa2797-ec6b-4d0a-b709-e9867a4d9b1e" />
<img style="width:100%; height:auto; display:block;" alt="변경 로그 다운로드 시나리오" src="https://github.com/user-attachments/assets/7a04679b-c81f-4e51-985a-62fc8c9ba45b" />
<img height="500" style="width:100%; height:auto; display:block;" alt="스냅샷 동기화 상태 정보 갱신" src="https://github.com/user-attachments/assets/5e742d76-9b2e-442b-b7e4-b77f500af101" />
<img style="width:100%; height:auto; display:block;"" alt="스냅샷 동기화 절차" src="https://github.com/user-attachments/assets/215ea8ac-4cb2-4f06-bdeb-adc41b096573" />

---
