# 인증 API 명세서
## 회원가입

POST /api/auth/signup

**Request**

```JSON
{
  "email" : "user@example.com",
  "password" : "password123",
  "name" : "홍길동",
  "role" : "USER"
}
```
**Response**

- SUCCESS 
```JSON
{ "id": 1, "email": "user@example.com", "name": "홍길동", "role": "USER" }
```
  

- FAIL 
```JSON
{ "code" : 500, "message" : "Fail" }
```

## 로그인

POST /api/auth/login

**Request**

```JSON
{
  "email" : "user@example.com",
  "password" : "password123"
}
```
**Response**

- SUCCESS 
```JSON
{ "id": 1, "email": "user@example.com", "name": "홍길동", "role": "USER" }
```

  

- FAIL 
```JSON
{ "code" : 401, "message" : "아이디 또는 비밀번호가 틀렸습니다." }
```

---

# [추가 예정] 위치 정보 API

## 위치 정보 저장

POST /api/location

**Request**

```JSON
{
  "latitude" : 37.123456,
  "longitude" : 127.123456,
  "timestamp" : "2024-05-08T10:00:00"
}

```

**Response**

* SUCCESS

```JSON
{ "code" : 200, "message" : "Success" }

```

* FAIL

```JSON
{ "code" : 500, "message" : "Fail" }

```

## 안심 존(Safe Zone) 설정

POST /api/location/safe-zone

**Request**

```JSON
{
  "zoneName" : "우리집",
  "latitude" : 37.123456,
  "longitude" : 127.123456,
  "radius" : 500
}

```

**Response**

* SUCCESS

```JSON
{ "code" : 200, "message" : "Success" }

```

* FAIL

```JSON
{ "code" : 500, "message" : "Fail" }

```

# [추가 예정] 회상 질문 및 답변 API

## 회상 질문 등록 (보호자용)

보호자가 환자에게 물어볼 질문과 정답 키워드를 등록합니다.

POST /api/recall/questions

**Request**

```JSON
{
  "protector_id" : 1,
  "patient_id" : 2,
  "question_text" : "오늘 점심에 무엇을 드셨나요?",
  "keywords" : ["비빔밥", "불고기", "한식"]
}

```

**Response**

* SUCCESS

```JSON
{ "code" : 200, "message" : "Success" }

```

* FAIL

```JSON
{ "code" : 500, "message" : "Fail" }

```

## 환자별 질문 리스트 조회

GET /api/recall/questions/{patient_id}

**Response**

* SUCCESS

```JSON
{
  "code" : 200,
  "message" : "Success",
  "data" : [
    {
      "question_id" : 10,
      "question_text" : "오늘 점심에 무엇을 드셨나요?",
      "keywords" : ["비빔밥", "불고기"]
    }
  ]
}

```

* FAIL

```JSON
{ "code" : 500, "message" : "Fail" }

```

## 회상 답변 제출 및 채점

POST /api/recall/answers

**Request**

```JSON
{
  "question_id" : 10,
  "user_answer" : "오늘 점심은 비빔밥을 먹었습니다."
}

```

**Response**

* SUCCESS

```JSON
{
  "code" : 200,
  "message" : "Success",
  "data" : {
    "is_correct" : true,
    "matched_keywords" : "비빔밥",
    "similarity_score" : 95
  }
}

```

* FAIL

```JSON
{ "code" : 500, "message" : "Fail" }

```

## 회상 답변 이력 조회(정답 여부, 생성 시간 포함)

GET /api/recall/answers/{question_id}

**Response**

* SUCCESS

```JSON
{
  "code" : 200,
  "message" : "Success",
  "data" : [
    {
      "answer_id" : 101,
      "user_answer" : "비빔밥",
      "is_correct" : true,
      "matched_keywords" : "비빔밥",
      "created_at" : "2024-05-08T20:00:00Z"
    }
  ]
}

```

* FAIL

```JSON
{ "code" : 500, "message" : "Fail" }

```