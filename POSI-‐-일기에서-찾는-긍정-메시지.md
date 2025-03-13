# 🤖 **POSI ‐ 일기에서 찾는 긍정 메시지**
🔗 [App store 바로가기](https://apps.apple.com/kr/app/posi-%EC%9D%BC%EA%B8%B0%EC%97%90%EC%84%9C-%EC%B0%BE%EB%8A%94-%EA%B8%8D%EC%A0%95-%EB%A9%94%EC%8B%9C%EC%A7%80/id6743114408)
> **"AI가 분석하는 긍정 메시지와 요약으로 매일 성장하는 나의 이야기"**

### 📖 **소개**

> 매일 일기를 작성하면서 AI가 **긍정적인 메시지와 요약**을 통해 사용자를 위로하고 응원하는 서비스입니다.  
> **자기성찰 + AI 코칭**을 결합하여 **심리적 안정**과 **동기 부여**를 제공합니다.

---

### 🌅 **미리보기**

<div align="center">
<table>
  <tr>
    <td><img src="https://github.com/user-attachments/assets/64eab858-e3d0-4db9-969a-c5f9e97db16f" width="150" height="325"></td>
    <td><img src="https://github.com/user-attachments/assets/0e38c762-e0e2-4b9b-83b1-5754a9cca24a" width="150" height="325"></td>
    <td><img src="https://github.com/user-attachments/assets/88dc8b77-697b-4c64-ac92-3cdc1a57d1bf" width="150" height="325"></td>
    <td><img src="https://github.com/user-attachments/assets/7a416673-f909-421f-98e9-ff5409d0dc55" width="150" height="325"></td>
  </tr>
</table>
</div>

---

### 🛠️ **버전 정보**

- **현재 버전** : `v1.0.0`

---

### ⏰ **개발 타임라인**

| 단계            | 기간                     |
|-----------------|--------------------------|
| **기획**        | 2025.02.09 ~ 2025.02.11  |
| **1차 MVP 개발** | 2025.02.12 ~ 2025.03.08  |

---

### 🧑‍💻 **사용 기술**

| 영역             | 사용 기술                                              |
|----------------|-----------------------------------------------------|
| **UI/UX**      | `SwiftUI`, `Swift`                                    |
| **Backend**    | `Java`, `Spring WebFlux`, `OpenAI API`                 |
| **Database**   | `AWS DynamoDB`, `Pinecone (SaaS)`                     |
| **Infrastructure** | `AWS (EC2, ALB, Code deploy)`                               |

---

### 💬 **핵심 기능**

- ✍️ **AI 일기 분석 및 요약**
- 🌈 **긍정적 메시지 자동 추천**
- 🗂️ **사용자 일기 데이터 안전 저장 (AWS, Pinecone)**

---

### 🚀 **Next Step**

- **UI 개선 및 사용자 피드백 반영**
- **AI 감정 분석 고도화**
- **자연어를 통한 관련 일기 검색**
- **글로벌 출시 준비**

---
### 아키텍처
<img src="https://github.com/user-attachments/assets/22e97530-efec-4197-b540-d64220c19a1c" width="100%">

### ✅ 구현 기능

**1. AI 일기 분석 API (비동기 기반 병렬 처리)**  
- Spring Webflux 기반 비동기 처리로 API 호출로 인한 IO blocking 최소화  
- OpenAI Embedding API로 일기 키워드 벡터 추출 및 중복 키워드 제거 

```mermaid
sequenceDiagram
    participant User as 사용자
    participant API as 일기 분석 API 서버
    participant DB as DynamoDB
    participant OpenAI as OpenAI API
    participant Pinecone as Pinecone VectorDB

    User->>API: 일기 분석 요청
    API->>DB: 사용자 사용량 조회
    DB-->>API: 사용량 데이터 반환
    alt Error : 사용량 초과
        API-->>User: BadRequeset 에러 : 사용량 초과
    else Error : 미등록 유저
        API-->>User: NotFound 에러 : 미등록 유저
    else 사용 가능
        API->>DB: 사용량 1 증가 (갱신)
        API->>DB: 기존 분석 결과 조회
        DB-->>API: 결과 응답
        alt 분석 결과 존재
            API-->>User: 기존 분석 결과 반환
        else 분석 결과 없음
            API->>OpenAI: 일기 분석 요청 (긍정적 피드백 포함)
            OpenAI-->>API: 분석 결과 반환
            API->>OpenAI: 키워드 추출 (Embedding API 호출)
            OpenAI-->>API: 키워드 벡터 반환
            API->>Pinecone: 중복 키워드 검색
            Pinecone-->>API: 중복 여부 반환
            API->>DB: 분석 결과 저장
            API-->>User: 새 분석 결과 반환
        end
    end
```

---

**2. 사용량 제한 기능 (24시간 20회)**  
- DynamoDB에 사용자별 사용 이력 저장  
- 요청 시 사용량 체크 → 초과 시 400 에러 응답  
---

**3. AI 프롬프트 엔지니어링**  
- Few-shot 프롬프트 사용으로 일관된 분석 결과 유지:  
  - 감정 분류, 핵심 주제 도출, 사용자 맞춤 긍정 피드백
---
