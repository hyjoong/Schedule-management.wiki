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

#### Board
- GET /board
- GET /board/:id
- GET /board/name
- POST /board
- PUT /board/:id
- DELETE /board/:id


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
    start : Date
    end : Date
}
```

#### Board
```javascript
{
    name : String 
    text: String
    userId : String,
    image : {
       data: Buffer, contentType: String
    }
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
}
```
- 실패 - 401 Conflict

## 모든 일정 조회

### GET /schedules

#### Request

none

#### Response
- 성공 - 200 OK
- 모든 일정 조회
```javascript 
[
   {
     "_id": "61a1d5f4e9b1d54d233c7ad0",
     "title": "게임하기",
     "userId": "61925a12ef93efabbe1bd530",
     "name": "hyjoong",
     "start": "2021-11-28T00:00:00.000Z",
     "end": "2021-11-29T00:00:00.000Z",
     "__v": 0,
     "id": "61a1d5f4e9b1d54d233c7ad0"
   },
   ..
]

 
```
- 실패 - 400 Conflict


## 특정 유저의 일정 조회

### GET /schedules/:name

#### Request

none

#### Response
- 성공 - 200 OK
- 특정 유저의 일정 조회
```javascript 
[
   {
     "_id": "61a1d5f4e9b1d54d233c7ad0",
     "title": "게임하기",
     "userId": "61925a12ef93efabbe1bd530",
     "name": "hyjoong",
     "start": "2021-11-28T00:00:00.000Z",
     "end": "2021-11-29T00:00:00.000Z",
     "__v": 0,
     "id": "61a1d5f4e9b1d54d233c7ad0"
   },
   ..
]

 
```
- 실패 - 404 Conflict

  

## 계획 추가

### POST /schedules

#### Request

```javascript
{
    "title":"계획 설명",
    "start":"계획 시작 날짜",
    "end":"계획 종료 날짜",
}
```

#### Response
- 성공 - 201 OK
```javascript
{
    "title":"계획 설명",
    "start":"계획 시작 날짜",
    "end":"계획 종료 날짜",
    "_id":"계획 id",
    "id":"계획 id",
    "userId": "유저 아이디",
    "name":"유저 이름"
    "__v" : "버전 키"
 
}
```
- 실패 - 401 Conflict



## 일정 삭제

### DELETE/schedules/:id
- 성공 - 204 OK

#### Request

none

#### Response
 
- 실패 - 403, 404 Conflict


## 모든 게시글 조회
### GET /board

#### Request

none

#### Response
- 성공 - 200 OK
- 모든 게시글 조회
```javascript 
[
   {
     "_id": "61a1d5f4e9b1d54d233c7ad0",
     "userId": "61925a12ef93efabbe1bd530",
     "name": "hyjoong2", 
     "text": "카페가기",
     "__v": 0,
     "id": "61a1d5f4e9b1d54d233c7ad0"
   },
     {
     "_id": "61a1d5f4e9b1d54d233c777",
     "userId": "61925a12ef93efabbe1bd111",
     "name": "hyjoong2", 
     "text": "공부하기",
     "__v": 0,
     "id": "61a1d5f4e9b1d54d233c777"
   },
   ...
]

 
```
- 실패 - 400 Conflict

...
