# Comment Get : /comment/:issue_id? (Get Method)

## Request-Header
|요청|값|설명|
|:---|---:|:---:|
|Authorization|token|서버에서 전달된 token(string)|


## Request-body
|요청|값|설명|
|:---|---:|:---:|
||||


## Request 예시
```json
//Get Method
/comment/{issue_id}
```

## Response (성공)
- url에 issue_id 값이 있으면 특정 comment 반환
- url에 idissue_id값이 없으면 모든 comment List를 반환


id: comment의 id
- user_id: comment 작성자 id
- issue_id: comment 작성된 issue의 id
- contents: comment 내용
- emoji: ": 이모티콘
- created:  comment 작성날짜

```json
{
    "result": [
        {
            "id": 2,
            "user_id": 1,
            "issue_id": 3,
            "contents": "댓글댓글댓글댓글댓글댓글2",
            "emoji": ":smiley:",
            "created": "2020-10-29T00:50:30.000Z"
        },
        {
            "id": 3,
            "user_id": 1,
            "issue_id": 3,
            "contents": "댓글댓글댓글댓글댓글댓글3",
            "emoji": ":smiley:",
            "created": "2020-10-29T00:50:30.000Z"
        },
        {
            "id": 5,
            "user_id": 1,
            "issue_id": 3,
            "contents": "댓글댓글댓글댓글댓글댓글111",
            "emoji": ":smiley:",
            "created": "2020-10-29T00:50:30.000Z"
        },
        {
            "id": 6,
            "user_id": 1,
            "issue_id": 3,
            "contents": "다시 댓글이다.",
            "emoji": "@_@",
            "created": "2020-11-21T00:00:00.000Z"
        },
        {
            "id": 7,
            "user_id": 1,
            "issue_id": 3,
            "contents": "배포 성공?",
            "emoji": "@_@",
            "created": "2020-11-21T00:00:00.000Z"
        },
        {
            "id": 8,
            "user_id": 2,
            "issue_id": 3,
            "contents": "api test",
            "emoji": ":smiley:",
            "created": "2020-11-05T14:50:30.000Z"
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

# comment insert : /comment (Post Method)

## Request-Header
|요청|값|설명|
|:---|---:|:---:|
|Authorization|token|서버에서 전달된 token(string)|


## Request-body
|요청|값|설명|
|:---|---:|:---:|
|issueId|Integer|issue id|
|contents| String|comment내용|
|created|String(YY-MM-DD HH:MM:SS)|comment 입력 시간|
|emoji|String|이모티콘|
|userId|Integer|comment 작성자 id|

## Request 예시
```json
//Post Method
/comment
```

## Response (성공)
- req.body의 값들이 유효하면 성공.
- 입력된 comment 값 반환
{
    "result": {
        "id": 8,
        "issue_id": "3",
        "contents": "api test",
        "created": "2020-11-05T14:50:30.000Z",
        "emoji": ":smiley:",
        "user_id": "2"
    }
}

```json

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

# comment update : /comment (Put Method)

## Request-Header
|요청|값|설명|
|:---|---:|:---:|
|Authorization|token|서버에서 전달된 token(string)|


## Request-body
|요청|값|설명|
|:---|---:|:---:|
|contents| String|comment내용|
|created|String(YY-MM-DD HH:MM:SS)|comment 수정 시간|
|emoji|String|이모티콘|
|userId|Integer|comment 작성자 id|


## Request 예시
```json
//Put Method
/comment
```

## Response (성공)
- req.body의 값들이 유효하면 성공.
- 변경된 값이 없으면 0반환, 성공하면 1반환
```json
{
    "result": 1
}
{
    "result": 0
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

# comment delete : /comment (Delete Method)

## Request-Header
|요청|값|설명|
|:---|---:|:---:|
|Authorization|token|서버에서 전달된 token(string)|


## Request-body
|요청|값|설명|
|:---|---:|:---:|
|id|Integer|comment ID|


## Request 예시
```json
// Dlete Method
/comment
```

## Response (성공)
- id값이 유효하면 성공
- 어떤값을 지워도 성공하면 1

```json
{
    "result": 1
}
```

## Response (실패) - 공통
- 존재하지 않는 id라면 0을 반환

```json
{
    "result": 0
}
```