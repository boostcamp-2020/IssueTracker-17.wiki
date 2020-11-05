## /user/ios-login

### Request-Header
| 요청 |   값 | 설명 |
| :--- | ---: | :--: |
| -    |    - |  -   |

### Request-body
| 요청       |                                                    값 |               설명                | optional |
| :--------- | ----------------------------------------------------: | :-------------------------------: | :--------: |
| type       |                                                     1 | 로그인 플랫폼 Github: 1, Apple: 2 |          |
| identifier |                                              12345678 |            계정 식별자            |          |
| name       |                                                 test1 |           계정 nickname           | o(type: 2)|
| profileUrl | https://avatars3.githubusercontent.com/u/12345678?v=4 |       계정 프로필 사진 url        | o(type: 2)|

### Request 예시
```json
http://115.85.181.19:3000/user/ios-login
```

### Response (성공)
- 로그인 성공시 jwt 토큰 반환

```json
{
  "token": "jwt.token.example."
}
```

### Response (실패) - 공통

* status: 401 UnAuthorized

```json
{
  "login": false
}
```