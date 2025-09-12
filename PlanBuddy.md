## 1. 기술 스택
- Swift, Javascript
- SwiftUI, UIKit, Firebase (Auth, Functions, firestore)

## 2. 기능 소개

[Download link](https://apps.apple.com/kr/app/planbuddy-%EA%B3%84%ED%9A%8D-%EC%8B%9C%EA%B0%84-%EA%B8%B0%EB%A1%9D-%EB%A3%A8%ED%8B%B4/id6748593892)
<div align="center">
<table>
  <tr>
    <td>
<img width="165" height="358.5" alt="intro" src="https://github.com/user-attachments/assets/cfef0ffe-c4c0-4010-99ec-c73027f9bd4a" />
</td>
    <td>
<img width="165" height="358.5" alt="screen1" src="https://github.com/user-attachments/assets/1e28c3b7-9afb-4a81-9dd7-32927095aca4" />
</td>
    <td>
<img width="165" height="358.5" alt="screen2" src="https://github.com/user-attachments/assets/38bb0276-e8cf-4555-97e4-fe30e0203223" />
</td>
    <td>
<img width="165" height="358.5" alt="screen3" src="https://github.com/user-attachments/assets/1e72a4f1-3e57-412a-9e8e-66485ff1b857" />
</td>
  </tr>
</table>
</div>

## 3. 개선 및 문제 해결

### 문제: iOS 로컬 알람 제한

#### 🧩 문제 정의
- 알람 등록시 iOS 제한으로 인해서 하나의 앱에서 64개 초과한 알람을 등록하지 못하는 이슈

#### 💡 해결 전략
- 최근 알람이 동작하도록 재배치 로직 구현
- 알람 추가, 변경, 삭제, 앱 실행시 알람 재배치

### 문제: 구독자를 위한 동기화 기능 구현
#### 🧩 문제 정의
- 무료 사용자가 구독자가 되는 순간 등록한 데이터 백업 및 동기화
- 구독자를 대상으로 등록한 기기에서 데이터 동기화 기능 제공
- 새로운 기기 추가시 데이터 동기화
- 하루 50개의 일정 및 기록 데이터, 최대 1000개의 라벨 정보, 100개의 루틴 정보, 100개의 통계(리포트) 데이터를 헤비 유저가 사용한다고 가정
- Firestore의 쓰기 요청은 10만건 당 0.09$으로 비용을 고려한 동기화 로직 구현
- 네트워크 환경이 아니더라도 데이터를 영구적 저장 및 추후 네트워크가 복구시 동기화 실행

#### 💡 해결 전략
- 이종 데이터 베이스 사용 (사용자 로컬 환경: SwiftData 프레임워크(RDBMS), 서버 백업 환경 : Firestore(DocumentDB))
- 서버 백업 환경 데이터 베이스 선정 이유
	- 서비스 고도화에 따른 데이터 변경 가능성 높다.
	- 서버 환경에서 사용자의 데이터를 집계하지 않는다.
	- Firebase authenticate 서비스와 연동이 용이
- 로컬 데이터 베이스 선정 이유
	- SwiftUI와 연동이 용이
	- 통계 기능을 통해서 데이터를 집계 요구사항 존재
	- 데이터 변경에 따른 일관성을 관리하기 용이 (ex: 라벨 변경시 적용한 일정, 기록, 루틴 데이터에 모두 반영)
- 동기화 전략
	- 로그 기반 동기화
		- 준 실시간으로 변경한 데이터를 여러 기기에서 일관성을 유지하기 위해서 사용
		- 5초의 지연과 로그 압축 적용하여 효율성 개선
		
	- 스냅샷 기반 동기화
		- 구독 상품 구입, 새로운 기기 등록, 오래된 기기 접속 등의 상황에서 일관성을 유지하기 위해서 사용
		- 로그는 90일 이후 삭제되기 때문에 90일 동안 동기화를 시도하지 않은 기기에 대해서는 일관성이 지켜지지 않음.
		- 라벨, 통계템플릿(보고서), 루틴은 도메인 하나에 대해서 전체 스냅샷 동기화 진행
		- 일정, 시간 기록은 사용자가 데이터를 요청하는 시점에 요청하는 시간대의 데이터에 대한 부분적인 스냅샷을 조회하여 동기화 진행