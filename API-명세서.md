요청하신 대로 숫자 목차 대신 마크다운 해시태그(`#`)를 사용하여 위키(Wiki)나 문서에 바로 활용하기 좋게 다시 정리해 드립니다.

---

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
* **Request Body**

```json
{
  "email": "user5@example.com",
  "password": "password123",
  "name": "홍길동",
  "role": "PATIENT",
  "ageGroup": 3,
  "gender": 1
}

```

> **보호자의 role :** PROTECTOR

* **Response (SUCCESS)**

```json
{
  "code": 200,
  "message": "Success",
  "data": {
    "id": 5,
    "email": "user5@example.com",
    "name": "홍길동",
    "role": "PATIENT",
    "ageGroup": 3,
    "gender": 1,
    "createdAt": "2026-05-09T01:26:00"
  }
}

```

### [POST] 로그인

* **URL:** `/api/auth/login`
* **Request Body**

```json
{
  "email": "user5@example.com",
  "password": "password123"
}

```

* **Response (SUCCESS)**

```json
{
  "code": 200,
  "message": "Success",
  "data": {
    "id": 5,
    "email": "user5@example.com",
    "name": "홍길동",
    "role": "PATIENT"
  }
}

```

* **Response (FAIL)**

```json
{
  "code": 401,
  "message": "아이디 또는 비밀번호가 틀렸습니다.",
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