# has_Assignee Get : /assignee/:issueId? (GET Method)   

> ### **주의사항 ( /:issueId 값을 꼭 넣어줘야합니다.)**

## Request-Header

| 요청          |    값 |             설명              |
| :------------ | ----: | :---------------------------: |
| Authorization | token | 서버에서 전달된 token(string) |


## Request-body

| 요청 |   값 | 설명 |
| :--- | ---: | :--: |
|      |      |      |


## Request 예시

```json
//GET Method
http://115.85.181.19:3000/assignee/3
```

## Response (성공)

- url에 issueId 값이 있으면 Issue가 가지고 있는 특정 label List를 반환

```json
{
    "result": [
        {
            "id": 4,
            "issue_id": 3,
            "user_id": 1,
            "user.id": 1,
            "user.type": 1,
            "user.identifier": "40164248",
            "user.name": "sunkest",
            "user.profile_url": "https://avatars3.githubusercontent.com/u/40164248?v=4"
        },
        {
            "id": 5,
            "issue_id": 3,
            "user_id": 2,
            "user.id": 2,
            "user.type": 2,
            "user.identifier": "12345678",
        }
    ]
}
```

## Response (실패) - 공통

```json
{
    "result": false
}
```

<br>

<br>

<br>

# has_Assignee insert : /assignee (POST Method)

> ### **한 명 추가할 때 사용하는 api입니다. 여러명 추가는 아래 PUT 사용**

## Request-Header

| 요청          |    값 |             설명              |
| :------------ | ----: | :---------------------------: |
| Authorization | token | 서버에서 전달된 token(string) |


## Request-body

| 요청       |   값 |            설명             |
| :--------- | ---: | :-------------------------: |
| issueId    |    3 |          이슈 번호          |
| assigneeId |    4 | assignee로 추가될 user의 ID |


## Request 예시

```json
//POST Method
http://115.85.181.19:3000/assignee
```

## Response (성공)

- req.body의 값들이 유효하면 성공.


```json
{
    "result": {
        "id": 5,
        "issue_id": 3,
        "user_id": 4
    }
}
```

## Response (실패) - 공통

- 존재하지않는 issue, user id일 때

```json
{
    "result": false
}
```

<br>

<br>

<br>

# has_Assignee update : /assignee (PUT Method)

### **여러 assignee insert, delete를 한번에 수행**

## Request-Header

| 요청          |    값 |             설명              |
| :------------ | ----: | :---------------------------: |
| Authorization | token | 서버에서 전달된 token(string) |


## Request-body

| 요청           |     값 |         설명          |
| :------------- | -----: | :-------------------: |
| issueId        |      3 |      issue의 id       |
| insertAssignee | [3, 4] | 추가할 user id 리스트 |
| deleteAssignee |    [1] | 삭제할 user id 리스트 |

> ### **주의사항 : Delete가  모두 완료된 후 Insert가 수행됩니다.**

<br>

## Request 예시

```json
//PUT Method
http://115.85.181.19:3000/assignee
```

## Response (성공)

- delete 성공한 데이터 개수, insert 성공한 데이터 개수 반환

```json
{
    "result": {
        "delete": 1,
        "insert": 2
    }
}
```

## Response (실패) - 공통

```json
{
    "result": false
}
```

<br>

<br>

<br>

# Assignee delete : /assignee (DELETE Method)

> ### **한 명 삭제할 때 사용하는 api입니다. 여러명 삭제는 PUT 사용**

## Request-Header

| 요청          |    값 |             설명              |
| :------------ | ----: | :---------------------------: |
| Authorization | token | 서버에서 전달된 token(string) |


## Request-body

| 요청       |   값 |           설명            |
| :--------- | ---: | :-----------------------: |
| issueId    |    3 |    해당되는 issue의 id    |
| assigneeId |    4 | 삭제할 assignee의 user id |


## Request 예시

```json
//DELETE Method
http://115.85.181.19:3000/assignee
```

## Response (성공)

- id값이 유효하면 성공

- 어떤값을 지워도 **성공하면 1을 반환**

  ```json
  {
      "result": 1
  }
  ```

- **존재하지 않는 id라면 0을 반환**

  ```json
  {
      "result": 0
  }
  ```

- Response (실패) - 공통


```json
{
    "result": false
}
```

