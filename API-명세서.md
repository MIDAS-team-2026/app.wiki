# 인증 API 명세서
## 회원가입

POST /api/auth/signup

Request

JSON
{
  "email" : "user@example.com",
  "password" : "password123",
  "name" : "홍길동",
  "role" : "USER"
}
Response

SUCCESS { "id": 1, "email": "user@example.com", "name": "홍길동", "role": "USER" }

  

FAIL { "code" : 500, "message" : "Fail" }

## 로그인

POST /api/auth/login

Request

JSON
{
  "email" : "user@example.com",
  "password" : "password123"
}
Response

SUCCESS { "id": 1, "email": "user@example.com", "name": "홍길동", "role": "USER" }

  

FAIL { "code" : 401, "message" : "아이디 또는 비밀번호가 틀렸습니다." }

# [추가 예정] 위치 정보 API
## 위치 정보 저장

POST /api/location

Request

JSON
{
  "latitude" : 37.123456,
  "longitude" : 127.123456,
  "timestamp" : "2024-05-08T10:00:00"
}
Response

SUCCESS { "code" : 200, "message" : "Success" }

FAIL { "code" : 500, "message" : "Fail" }

## 안심 존(Safe Zone) 설정

POST /api/location/safe-zone

Request

JSON
{
  "zoneName" : "우리집",
  "latitude" : 37.123456,
  "longitude" : 127.123456,
  "radius" : 500
}
Response

SUCCESS { "code" : 200, "message" : "Success" }

FAIL { "code" : 500, "message" : "Fail" }

# [추가 예정] 회상 질문 API
## 회상 질문 리스트 조회

GET /api/recall/questions

Response

SUCCESS { "code" : 200, "message" : "Success", "data" : [ { "question_seq" : 1, "content" : "오늘 점심에 무엇을 드셨나요?" }, { "question_seq" : 2, "content" : "어제 누구를 만나셨나요?" } ]}

FAIL { "code" : 500, "message" : "Fail" }

## 회상 답변 제출

POST /api/recall/answers

Request

JSON
{
  "question_seq" : 1,
  "answer_content" : "비빔밥을 먹었습니다."
}
Response

SUCCESS { "code" : 200, "message" : "Success" }

FAIL { "code" : 500, "message" : "Fail" }

## 회상 답변 내역 조회

GET /api/recall/answers/{user_seq}

Response

SUCCESS { "code" : 200, "message" : "Success", "data" : [ { "answer_seq" : 101, "question_content" : "오늘 점심에 무엇을 드셨나요?", "answer_content" : "비빔밥", "created_at" : "2024-05-08" } ]}

FAIL { "code" : 500, "message" : "Fail" }