### API 명세서


### API 목록

#### Schedule
- GET /Schedules
- GET /Schedules/:id
- GET /Schedules/name
- POST /Schedules
- PUT /Schedules/:id
- DELETE /Schedules/:id

#### Auth
- GET /auth/me
- POST /auth/signup
- POST /auth/login


## Schema
 
#### User

```javascript 
{
    name : String
    email : String
    password : String
}
```

#### Schedule
```javascript
{
    title : String
    userId : String
    name : String
    start : String
    end : String
}
```

## 회원가입

### POST /auth/signup

#### Request
```javascript
{
    "password":"비밀번호",
    "name":"ID",
    "email":"이메일"
}
```

#### Response
- 성공 - 201 OK
- 실패 - 409 Conflict




## 로그인

### POST /auth/login

#### Request

```javascript
{
    "name":"ID",
    "password":"비밀번호",
}
```

#### Response
- 성공 - 200 OK
```javascript
{
    token
    name
}
```
- 실패 - 401 Conflict