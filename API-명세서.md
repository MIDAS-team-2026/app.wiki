# AI 기반 인지 건강 관리 시스템 API 명세서

## 0. 공통 응답 규격 (ApiResponse)

```JSON
{
  "code": 200,          // HTTP 상태 코드 또는 커스텀 코드
  "message": "Success", // 응답 메시지
  "data": { ... }       // 실제 데이터 (없을 경우 null)
}

```

---

## 1. 인증 (Authentication) API

### [POST] 회원가입

* **URL:** `/api/auth/signup`
* **Request Body**

```JSON
{
  "email": "user5@example.com",
  "password": "password123",
  "name": "홍길동",
  "role": "PATIENT",
  "ageGroup": 3,
  "gender": 1
}

```

* **Response (SUCCESS)**

```JSON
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

```JSON
{
  "email": "user5@example.com",
  "password": "password123"
}

```

* **Response (SUCCESS)**

```JSON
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

```JSON
{
  "code": 401,
  "message": "아이디 또는 비밀번호가 틀렸습니다.",
  "data": null
}

```

---

## 2. 위치 정보 (Location) API

### [POST] 실시간 위치 저장

* **URL:** `/api/location`
* **Request Body**

```JSON
{
  "userId": 5,
  "latitude": 37.123456,
  "longitude": 127.123456
}

```

* **Response**

```JSON
{ "code": 200, "message": "Success", "data": null }

```

### [POST] 안심구역(Safe Zone) 설정

* **URL:** `/api/location/safezone`
* **Request Body**

```JSON
{
  "userId": 5,
  "centerLatitude": 37.123456,
  "centerLongitude": 127.123456,
  "radius": 500
}

```

* **Response**

```JSON
{ "code": 200, "message": "Success", "data": null }

```

### [GET] 안심구역 이탈 여부 확인

* **URL:** `/api/location/check-safezone/{userId}`
* **Response**

```JSON
{
  "code": 200,
  "message": "Success",
  "data": true 
}

```

---