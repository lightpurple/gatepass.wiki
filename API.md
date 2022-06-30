# 유저
## 조회
```http
GET /users
```

* Request
```
N/A
```
* Response
```json
SUCCESS
{
  "code": 200,
  "message": "OK",
  "result": {
    "users": [
      {
        "id": 1,
        "name": "test",
        "phone": "01012345678",
        "serial_number": "1234567890a",
        "created_at": "2022-06-21T15:36:33.000Z",
        "updated_at": "2022-06-21T15:40:48.000Z",
        "deleted_at": null
      }
    ]
  }
}
```

## 생성
```http
POST /users
```

* Request
```json
{
	"name": "testuser",
	"phone": "01098765432",
	"serialNumber": "1234567890b"
}
```

* Response
```json
SUCCESS
{
  "code": 200,
  "message": "OK",
  "result": {
    "user": {
      "id": 5,
      "name": "testuser",
      "phone": "01098765432",
      "serial_number": "1234567890b",
      "updated_at": "2022-06-30T06:19:44.718Z",
      "created_at": "2022-06-30T06:19:44.718Z"
    }
  }
}
```
```json
FAIL
- 특정 값이 들어오지 않은 경우
{
  "code": 400,
  "message": "some value is invalid"
}

- 동일한 유저가 있을 경우
{
  "code": 409,
  "message": "The user(5) already exist"
}
```

## 수정
```http
PUT /users/:user-id
```

* Request
```json
{
	"name": "testuser1",
	"phone": "01098765430",
	"serialNumber": "1234567890c"
}
```

* Response
```json
SUCCESS
{
  "code": 200,
  "message": "OK",
  "result": {
    "user": {
      "id": 5
    }
  }
}
```
```json
FAIL
- user-id로 잘못된 값이 들어온 경우
{
  "code": 400,
  "message": "userId is NaN"
}

- user-id에 해당하는 유저가 없을 경우
{
  "code": 404,
  "message": "The user(54) does not exist"
}
```

## 삭제
```http
DELETE /users/:user-id
```

* Request
```
N/A
```

* Response
```json
SUCCESS
{
  "code": 200,
  "message": "OK",
  "result": {}
}
```
```json
FAIL
- user-id로 잘못된 값이 들어온 경우
{
  "code": 400,
  "message": "userId is NaN"
}

- user-id에 해당하는 유저가 없을 경우
{
  "code": 404,
  "message": "The user(5) does not exist"
}
```

## 유저 권한 확인
```http
GET /users/:user-id/terminals
```

* Request

```
N/A
```

* Response
```json
SUCCESS
{
  "code": 200,
  "message": "OK",
  "result": {
    "terminals": [
      {
        "id": 1,
        "number": "000001",
        "created_at": "2022-06-21T15:46:10.000Z",
        "updated_at": "2022-06-21T15:46:10.000Z"
      }
    ]
  }
}
```
```json
FAIL
- user-id로 잘못된 값이 들어온 경우
{
  "code": 400,
  "message": "userId is NaN"
}

- user-id에 해당하는 유저가 없을 경우
{
  "code": 404,
  "message": "The user(1) does not exist"
}
```

## 유저 권한 추가
```http
POST /users/:user-id/terminals
```

* Request
```json
{
	"terminalId": 1
}
```

* Response
```json
SUCCESS
{
  "code": 200,
  "message": "OK",
  "result": {
    "terminal": {
      "id": 2,
      "number": "000002",
      "created_at": "2022-06-21T15:46:10.000Z",
      "updated_at": "2022-06-21T15:46:10.000Z",
      "deleted_at": null
    }
  }
}
```
```json
FAIL
- user-id로 잘못된 값이 들어온 경우
{
  "code": 400,
  "message": "userId is NaN"
}

- terminalId로 잘못된 값이 들어온 경우
{
  "code": 400,
  "message": "terminalId is NaN"
}

- user-id에 해당하는 유저가 없을 경우
{
  "code": 404,
  "message": "The user(2) does not exist"
}

- terminalId에 해당하는 터미널이 없을 경우
{
  "code": 404,
  "message": "The terminal(2) does not exist"
}

- terminalId에 해당하는 터미널에 대한 권한이 이미 있을 경우
{
  "code": 409,
  "message": "The user(2) already has grant for terminal(2)"
}
```

# 터미널
## 조회
```http
GET /terminals
```

* Request

```
N/A
```

* Response
```json
SUCCESS
{
  "code": 200,
  "message": "OK",
  "result": {
    "terminals": [
      {
        "id": 2,
        "number": "000002",
        "created_at": "2022-06-21T15:46:10.000Z",
        "updated_at": "2022-06-21T15:46:10.000Z",
        "deleted_at": null
      }
    ]
  }
}
```

## 생성
```http
POST /terminals
```

* Request
```json
{
	"number": "000005"
}
```

* Response
```json
SUCCESS
{
  "code": 200,
  "message": "OK",
  "result": {
    "terminal": {
      "id": 5,
      "number": "000005",
      "updated_at": "2022-06-30T06:50:55.952Z",
      "created_at": "2022-06-30T06:50:55.952Z"
    }
  }
}
```
```json
FAIL
- 특정 값이 들어오지 않은 경우
{
  "code": 400,
  "message": "some value is invalid"
}

- 동일한 number를 가진 터미널이 있을 경우
{
  "code": 409,
  "message": "The terminal(5) already exist"
}
```

## 수정
```http
PUT /terminals/:terminal-id
```

* Request
```json
{
	"number": "000006"
}
```

* Response
```json
SUCCESS
{
  "code": 200,
  "message": "OK",
  "result": {
    "terminal": {
      "id": 5
    }
  }
}
```
```json
FAIL
- terminal-id로 잘못된 값이 들어온 경우
{
  "code": 400,
  "message": "terminalId is NaN"
}

- terminal-id에 해당하는 유저가 없을 경우
{
  "code": 404,
  "message": "The terminal(54) does not exist"
}
```

## 삭제
```http
DELETE /terminals/:terminal-id
```

* Request

```
N/A
```

* Response
```json
SUCCESS
{
  "code": 200,
  "message": "OK",
  "result": {}
}
```
```json
FAIL
- terminal-id로 잘못된 값이 들어온 경우
{
  "code": 400,
  "message": "terminalId is NaN"
}

- terminal-id에 해당하는 유저가 없을 경우
{
  "code": 404,
  "message": "The terminal(5) does not exist"
}
```

# 로그
## 조회
```http
GET /logs
```

* Request

```
N/A
```

* Response
```json
SUCCESS
{
  "code": 200,
  "message": "OK",
  "result": {
    "logs": [
      {
        "id": 1,
        "user_id": 1,
        "user_name": "testuser",
        "user_phone": "01012345678",
        "terminal_id": 2,
        "terminal_number": "000002",
        "status": "성공",
        "created_at": "2022-06-21T16:10:52.000Z",
        "updated_at": "2022-06-21T16:10:52.000Z",
        "deleted_at": null
      }
    ]
  }
}
```

## 생성
```http
DELETE /logs
```

* Request
```json
{
	"logs": [1]
}
```

* Response
```json
SUCCESS
{
  "code": 200,
  "message": "OK",
  "result": {}
}
```
```json
FAIL
- 특정 값이 들어오지 않은 경우
{
  "code": 400,
  "message": "some value is invalid"
}

- logs에 number가 아닌 값이 들어있는 경우
{
  "code": 400,
  "message": "logId is NaN"
}
```

# 인증
## 터미널 인증
```http
POST /auth/terminal
```

* Request
```json
{
	"terminalNumber": "000006",
	"serialNumber": "1234567890a"
}
```

* Response
```json
SUCCESS
{
  "code": 200,
  "message": "OK",
  "result": {}
}
```
```json
FAIL
- 특정 값이 들어오지 않은 경우
{
  "code": 400,
  "message": "some value is invalid"
}

- serialNumber를 가진 유저가 없을 경우
{
  "code": 404,
  "message": "The user does not exist"
}

- terminalNumber를 가진 유저가 없을 경우
{
  "code": 404,
  "message": "The terminal does not exist"
}

- 유저가 해당 터미널에 대한 권한이 없을 경우
{
  "code": 403,
  "message": "The user(2) does not have grant for terminal(5)"
}
```

# 관리자
## 생성
```http
POST /admin
```

* Request
```json
{
	"email": "admin@gatepass.com",
	"password": "xxxxxxx"
}
```

* Response
```json
SUCCESS
{
  "code": 200,
  "message": "OK",
  "result": {
    "admin": {
      "id": 16,
      "email": "admin@gatepass.com",
      "updated_at": "2022-06-30T12:42:13.770Z",
      "created_at": "2022-06-30T12:42:13.770Z"
    }
  }
}
```
```json
FAIL
- 특정 값이 들어오지 않은 경우
{
  "code": 400,
  "message": "some value is invalid"
}

- 동일한 email을 가진 관리자가 있을 경우
{
  "code": 409,
  "message": "The admin(16) already exist"
}
```
