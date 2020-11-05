# milestone Get : /milestone/:milestone_id? (Get Method)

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
/milestone/{milestone_id}

```

## Response (성공)
- url에 id 값이 있으면 특정 milestone 반환
- url에 id 값이  없으면 모든 milestone List를 반환


id: milestone의 id
- id: milestone id
- title: milestone 제목
- contents: milestone 내용
- until: ": milestone 마감기한
- status: open/closed 상태

```json
{
    "result": [
        {
            "id": 3,
            "title": "test3",
            "contents": "hello world3",
            "until": "2020-10-28T02:08:30.000Z",
            "status": 2
        },
        {
            "id": 6,
            "title": "test",
            "contents": "hello world",
            "until": "2020-10-29T03:30:00.000Z",
            "status": 1
        },
        {
            "id": 7,
            "title": "새로운 돌 프로젝트2",
            "contents": "새로운 프로젝트",
            "until": "2020-11-22T00:00:00.000Z",
            "status": 0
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

# milestone insert : /milestone (Post Method)

## Request-Header
|요청|값|설명|
|:---|---:|:---:|
|Authorization|token|서버에서 전달된 token(string)|


## Request-body
|요청|값|설명|
|:---|---:|:---:|
|title|String|milestone 제목|
|contents| String|milestone 내용|
|until|String(YY-MM-DD HH:MM:SS)|milestone 마감기한|
|status|Integer|open/closed 상태|

## Request 예시
```json
//Post Method
/milestone
```

## Response (성공)
- req.body의 값들이 유효하면 성공.
- 입력된 milestone 값 반환
{
    "result": {
        "id": 8,
        "title": "testtest",
        "contents": "apit test",
        "until": "2020-12-01T03:30:00.000Z",
        "status": "1"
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

# milestone update : /milestone (Put Method)

## Request-Header
|요청|값|설명|
|:---|---:|:---:|
|Authorization|token|서버에서 전달된 token(string)|


## Request-body
|요청|값|설명|
|:---|---:|:---:|
|contents| String|milestone내용|
|created|String(YY-MM-DD HH:MM:SS)|milestone 수정 시간|
|emoji|String|이모티콘|
|userId|Integer|milestone 작성자 id|


## Request 예시
```json
//Put Method
/milestone
```

## Response (성공)
- req.body의 값들이 유효하면 성공.
- 성공시 true 반환
```json
{
    "result": true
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

# milestone delete : /milestone (Delete Method)

## Request-Header
|요청|값|설명|
|:---|---:|:---:|
|Authorization|token|서버에서 전달된 token(string)|


## Request-body
|요청|값|설명|
|:---|---:|:---:|
|id|Integer|milestone ID|


## Request 예시
```json
// Dlete Method
/milestone
```

## Response (성공)
- 성공시 true 반환


```json
{
    "result": true
}
```

## Response (실패) - 공통
- 실패시 false 반환

```json
{
    "result": false
}
```