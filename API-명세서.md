# AI 기반 인지 건강 관리 시스템 API 명세서

## 공통 응답 규격 (ApiResponse)

```json
{
  "code": 200,          // HTTP 상태 코드 또는 서비스 커스텀 코드
  "message": "Success", // 응답 메시지 (Success, Fail, 에러 사유 등)
  "data": { ... }       // 실제 결과 데이터 (없을 경우 null)
}

```

---

## 인증 (Authentication) API

### [POST] 회원가입

* **URL:** `/api/auth/signup`
* **설명:** 새로운 사용자를 등록합니다.
* **Request Body**

```json
{
  "phone": "01000000000",
  "password": "password123",
  "name": "가나다",
  "role": "PATIENT",
  "ageGroup": 20,
  "gender": 0
}
```

> **보호자의 role :** PROTECTOR

* **Response (SUCCESS)**

```JSON
{
  "code": 200,
  "message": "Success",
  "data": {
    "id": 4,
    "phone" : "01000000000",
    "name": "가나다",
    "role": "PATIENT",
    "patientCode": "BFF5A6DF",
    "connectedUserId": null,
    "targetPatient": null,
    "protectors": [],
    "ageGroup": "20",
    "gender": "0",
    "createdAt": "2026-05-13T15:35:44.7884833",
    "chatSessions": [],
    "recallQuestions": []
  }
}
```

---

### [POST] 로그인

* **URL:** `/api/auth/login`
* **설명:** 아이디와 비밀번호를 확인하고 접근 권한 증명인 JWT 토큰을 발급합니다.
* **Request Body**

```json
{
  "phone": "01000000000",
  "password": "password123"
}
```

* **Response (SUCCESS)**

> **참고:** `LoginDTO` 규격에 맞춰 비밀번호를 제외한 정보와 JWT 토큰을 반환합니다.

```json
{
    "code": 200,
    "message": "Success",
    "data": {
        "phone": "010-0000-0000",
        "token": "eyJhbGciOiJIUzI1N...",
        "role": "PATIENT"
    }
}
```

* **Response (FAIL)**

> **참고:** 전역 예외 처리를 통해 아이디가 없거나 비밀번호가 틀린 경우 `401 Unauthorized` 에러로 변환하여 응답합니다.

```json
{
  "code": 401,
  "message": "아이디 또는 비밀번호가 일치하지 않습니다.",
  "data": null
}
```

---

### [POST] 보호자-환자 연동

* **URL:** `/api/auth/link`
* **설명:** 보호자가 환자의 8자리 난수 코드를 입력하여 두 계정을 연결합니다. 성공 시 양측의 `connectedUserId`가 업데이트됩니다.
* **Request Body**

```json
{
  "protectorId": 10,
  "patientCode": "A1B2C3D4"
}
```

> **patientCode :** 환자 가입 시 발급된 8자리 고유 코드

* **Response (SUCCESS)**

```json
{
  "code": 200,
  "message": "Success",
  "data": null
}
```

* **Response (FAIL - 존재하지 않는 코드)**

```json
{
  "code": 400,
  "message": "존재하지 않는 환자 코드입니다.",
  "data": null
}
```

* **Response (FAIL - 권한 부족)**

```json
{
  "code": 400,
  "message": "보호자 계정만 환자를 등록할 수 있습니다.",
  "data": null
}
```

---

## 위치 정보 (Location) API

### [POST] 실시간 위치 저장

* **URL:** `/api/location`
* **Request Body**

```json
{
  "userId": 5,
  "latitude": 37.123456,
  "longitude": 127.123456
}

```

* **Response**

```json
{ "code": 200, "message": "Success", "data": null }

```

### [POST] 안심 구역 (Safe Zone) 설정

* **URL:** `/api/location/safezone`
* **Request Body**

```json
{
  "userId" : 5,
  "zoneName" : "우리집",
  "latitude" : 37.5660,
  "longitude" : 126.9780,
  "radius" : 500.0
}

```

* **Response**

```json
{ "code": 200, "message": "Success", "data": null }

```

---

### [GET] 실시간 최신 위치 조회 (보호자용)

* **URL:** `/api/location/current/{userId}`
* **Response (SUCCESS)**

```json
{
  "code": 200,
  "message": "Success",
  "data": {
    "latitude": 37.5665,
    "longitude": 126.9780,
    "recordedAt": "2026-05-09T14:30:00"
  }
}

```

* **Response (FAIL)**

```json
{
  "code": 404,
  "message": "위치 정보가 없습니다.",
  "data": null
}

```

---

### [GET] 일일 이동 동선 리포트 조회 (보호자용)

* **URL:** `/api/location/route/{userId}?date={YYYY-MM-DD}`
* **Query Parameter:** `date` (예: 2026-05-09)
* **Response (SUCCESS)**

```json
{
  "code": 200,
  "message": "Success",
  "data": [
    { "latitude": 37.5660, "longitude": 126.9780, "recordedAt": "2026-05-09T09:00:00" },
    { "latitude": 37.5670, "longitude": 126.9790, "recordedAt": "2026-05-09T10:30:00" },
    { "latitude": 37.5680, "longitude": 126.9800, "recordedAt": "2026-05-09T14:30:00" }
  ]
}

```

> **참고:** 해당 날짜에 데이터가 없으면 `data`에 빈 배열 `[]`이 반환

---

### [GET] 안심구역 이탈 여부 확인

* **URL:** `/api/location/check-safezone/{userId}`
* **Response (SUCCESS)**

```json
{
  "code": 200,
  "message": "Success",
  "data": true   // true: 구역 내 있음, false: 구역 이탈함
}

```

## 회상 질문 (Recall Question) API

### [GET] 사용자별 회상 질문 목록 조회

* **URL:** `/questions/{userId}`
* **설명:** 특정 사용자(환자)에게 할당된 맞춤형 회상 질문 목록과 메타데이터(질문 유형, 카테고리, 키워드 등)를 조회합니다.
* **Path Variable**
* `userId`: 질문 목록을 조회할 사용자의 고유 ID (Integer)


* **Response (SUCCESS)**

```json
[
  {
    "questionId": 10,
    "questionText": "어제 저녁으로 무엇을 드셨나요?",
    "questionType": "RECENT_MEMORY",
    "category": "식사",
    "keywords": ["된장찌개", "밥", "김치"]
  },
  {
    "questionId": 11,
    "questionText": "가장 친한 친구의 이름은 무엇인가요?",
    "questionType": "LONG_TERM_MEMORY",
    "category": "인물",
    "keywords": ["김철수", "철수"]
  }
]

```

---

### [PUT] 회상 질문 메타데이터 수정

* **URL:** `/{id}` *(참고: 컨트롤러 경로 매핑에 따라 `/questions/{id}` 일 수 있음)*
* **설명:** 특정 회상 질문에 대한 질문 유형, 기대하는 답변, 정답 판단을 위한 키워드 배열을 수정 및 업데이트합니다.
* **Path Variable**
* `id`: 수정할 회상 질문의 고유 ID (Long)


* **Request Body**

```json
{
  "questionType": "RECENT_MEMORY",
  "expectedAnswer": "어제 저녁은 된장찌개를 먹었습니다.",
  "keywords": [
    "된장찌개",
    "저녁",
    "식사"
  ]
}

```

* **Response (SUCCESS)**

```json
"질문 메타데이터가 성공적으로 업데이트되었습니다."

```

---

## 음성 (Voice) API

### [POST] 음성 답변 파일 업로드

* **URL:** `/api/voice/upload`
* **Request Parameters**

| 명칭 | 변수명 | 설명 |
| --- | --- | --- |
| 음성 파일 | `file` - MultipartFile | 환자의 답변이 녹음된 음성 파일 (`.wav) |
| sessionId | Text - Integer | - |
| userId | Text - Long | - |
| recallQuestionId | Text - Long | 선택(required = false) |
| answerRole | Text - String | 선택(required = false) |

* **Response (SUCCESS)**

```json
{
    "code": 200,
    "message": "Success",
    "data": {
        "audioRecordId": 3,
        "audioFilePath": "https://cognitive-storage.s3.amazonaws.com/81dbb9b6-1a60-41b5-a186-72ac1baf3eac.wav",
        "turnOrder": 3,
        "recordedAt": "2026-05-13T16:52:33.0896059"
    }
}

```

* **Response (FAIL - 파일이 비어있는 경우)**

```json
{
  "code": 400,
  "message": "파일이 비어있습니다.",
  "data": null
}

```

* **Response (FAIL - 서버 및 S3 업로드 오류)**

```json
{
  "code": 500,
  "message": "파일 업로드 중 오류가 발생했습니다: [에러 메시지]",
  "data": null
}

```

> **참고:** 업로드된 파일은 S3 버킷에 저장 및 반환된 URL은 추후 AI 분석 서버에 전달하여 분석을 요청할 때 사용

---

### [POST] STT 결과 업데이트

* **URL:** `/stt`
* **설명:** STT(Speech-to-Text) 분석 결과로 변환된 텍스트를 특정 오디오 녹음 기록(`AudioRecord`)에 반영 및 업데이트합니다.
* **Request Body**

```json
{
  "recordId": 1,
  "transcriptText": "오늘 날씨가 참 좋아서 산책을 다녀왔어."
}

```

* **Response (SUCCESS)**

```json
{
  "code": 200,
  "message": "Success",
  "data": null
}

```

> **참고:** 필수 파라미터(`recordId`, `transcriptText`) 누락 시 **400 Bad Request**가 반환되며, 존재하지 않는 `recordId`일 경우 **404 Not Found**가 반환됩니다.

---

### [GET] 세션별 녹음 기록 조회

* **URL:** `/session/{sessionId}/records`
* **설명:** 특정 채팅 세션에서 발생한 모든 음성 녹음 기록 목록(STT 변환 텍스트, 오디오 파일 경로, 답변 역할 등)을 조회합니다.
* **Path Variable**
* `sessionId`: 녹음 기록을 조회할 세션의 고유 ID (Long)


* **Response (SUCCESS)**

```json
[
  {
    "recordId": 1,
    "transcriptText": "어제는 친구를 만나서 점심을 먹었어.",
    "audioFilePath": "https://bucket-name.s3.region.amazonaws.com/audio/session_1/record_1.wav",
    "answerRole": "INITIAL",
    "recallQuestionId": null
  },
  {
    "recordId": 2,
    "transcriptText": "친구랑 김치찌개를 먹었지.",
    "audioFilePath": "https://bucket-name.s3.region.amazonaws.com/audio/session_1/record_2.wav",
    "answerRole": "RECALL",
    "recallQuestionId": 10
  }
]

```

> **참고:** `answerRole`은 해당 녹음의 성격을 구분하며, 일반 초기 답변인 경우 `INITIAL`, 특정 회상 질문에 대한 답변인 경우 `RECALL`로 표시됩니다. `RECALL`인 경우 연관된 `recallQuestionId`가 함께 반환됩니다.

---

## 대화 세션 생성

### [POST] 대화 세션 생성

* **URL:** `/api/chat/session/start?userId=1`
* **Response (SUCCESS)**

```json
{
    "code": 200,
    "message": "Success",
    "data": 1
}

```

---

## AI 분석 (AI Analysis) API

### [POST] 발화별 분석 결과 수신

* **URL:** `/api/ai/analysis/record`
* **설명:** 발화별 분석 결과(음성 및 텍스트 특징)를 수신하여 녹음 기록을 업데이트합니다.
* **Request Body**

```json
{
  "recordId": 1,
  "transcriptText": "오늘 아침에 된장찌개를 먹었어요."
}

```

* **Response (SUCCESS)**

```json
{
  "code": 200,
  "message": "Success",
  "data": null
}

```

### [POST] 회상 분석 결과 수신

* **URL:** `/api/ai/analysis/recall`
* **설명:** 과거 및 현재의 녹음 기록을 비교한 회상 분석 결과(유사도, 키워드 점수 등)를 수신하고 저장합니다.
* **Request Body**

```json
{
  "recallQuestionId": 10,
  "pastRecordId": 1,
  "currentRecordId": 2,
  "similarityScore": 85.5,
  "keywordScore": 90.0,
  "finalRecallScore": 87.5
}

```

* **Response (SUCCESS)**

```json
{
  "code": 200,
  "message": "Success",
  "data": null
}

```

> **참고:** 첫 질문 시 `pastRecordId` - 0 or `null`

### [POST] 최종 위험도 결과 수신

* **URL:** `/api/ai/analysis/risk`
* **설명:** 채팅 세션의 최종 인지 건강 위험도 분석 결과를 수신하고 저장합니다.
* **Request Body**

```json
{
  "sessionId": 1,
  "speechScore": 65.0,
  "textScore": 72.5,
  "recallScore": 80.0,
  "finalRiskScore": 75.5,
  "riskLevel": "위험"
}

```

> **알림 로직 :** `finalRiskScore`가 70점 이상일 경우, 등록된 보호자들에게 위험 알림(Push 등)이 자동으로 발송됩니다.

* **Response (SUCCESS)**

```json
{
  "code": 200,
  "message": "Success",
  "data": null
}

```

---

### [GET] 세션 분석 요약 조회

* **URL:** `/api/ai/session/{sessionId}/summary`
* **설명:** 특정 채팅 세션의 최종 인지 건강 위험도 및 영역별(음성, 텍스트, 회상) 분석 점수 요약을 조회합니다.
* **Path Variable**
* `sessionId`: 요약 정보를 조회할 세션의 고유 ID (Long)


* **Response (SUCCESS)**

```json
{
  "code": 200,
  "message": "Success",
  "data": {
    "sessionId": 1,
    "finalRiskScore": 75.5,
    "riskLevel": "위험",
    "speechScore": 65.0,
    "textScore": 72.5,
    "recallScore": 80.0,
    "analyzedAt": "2026-05-26T01:26:23"
  }
}

```

> **참고:** `analyzedAt`은 해당 세션의 분석이 완료된 최종 시각을 의미합니다.

---

### [POST] 채팅 세션 종료 및 분석 트리거

* **URL:** `/api/ai/chat/session/{sessionId}/complete`
* **설명:** 진행 중인 채팅 세션을 종료 상태로 변경하고, AI 분석을 위한 배치(Batch) 작업을 즉시 트리거합니다.
* **Path Variable**
* `sessionId`: 종료 및 분석을 진행할 세션의 고유 ID (Long)


* **Response (SUCCESS)**

```json
{
  "code": 200,
  "message": "Success",
  "data": "세션이 성공적으로 종료되었으며 분석 트리거가 완료되었습니다."
}

```

> **알림 로직:** 세션 종료와 동시에 백그라운드에서 `completeSessionAndTriggerBatch`가 실행되어 비동기적으로 대화 기록에 대한 AI 분석이 시작됩니다.