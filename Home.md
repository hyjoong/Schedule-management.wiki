### API 명세 도출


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

#### Schedule
```javascript
{
title : String,
userId : String
name : String
start : String
end : String
}
```


#### User

```javascript 
{
name : String
email : String
password : String
}
```