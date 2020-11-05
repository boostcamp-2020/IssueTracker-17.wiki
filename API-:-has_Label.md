# has_Label Get : /has-label/:issueId? (Get Method)   *주의사항 ( /:issueId 값을 꼭 넣어줘야합니다.)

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
http://115.85.181.19:3000/has-label/4
```

## Response (성공)
- url에 issueId 값이 있으면 Issue가 가지고 있는 특정 label List를 반환

```json
{
    "result": [
        {
            "title": "Back-End",
            "contents": "BackEndLabel",
            "color": "#00FF00"
        },
        {
            "title": "Front-End",
            "contents": "FrontEndLabel",
            "color": "#FF0000"
        },
        {
            "title": "IOS",
            "contents": "IOSLabel",
            "color": "#0000FF"
        },
        {
            "title": "Setting",
            "contents": "SettingLabel",
            "color": "#33AA88"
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

# has_Label insert : /has-label (Post Method)

## Request-Header
|요청|값|설명|
|:---|---:|:---:|
|Authorization|token|서버에서 전달된 token(string)|


## Request-body
|요청|값|설명|
|:---|---:|:---:|
|issueId|3|이슈 번호|
|labelId|[3,4]|라벨 번호 리스트|


## Request 예시
```json
//Post Method
http://115.85.181.19:3000/has-label
```

## Response (성공)
- req.body의 값들이 유효하면 성공.


```json
{
    "result": [
        {
            "id": 5,
            "label_id": 3,
            "issue_id": 3
        },
        {
            "id": 6,
            "label_id": 4,
            "issue_id": 3
        }
    ]
}
```

## Response (실패) - 공통
- 존재하지않는 issue, label id일 때

```json
{
    "result": false
}
```

<br>

<br>

<br>

# has_Label update : /has-label (Put Method)

## Request-Header
|요청|값|설명|
|:---|---:|:---:|
|Authorization|token|서버에서 전달된 token(string)|


## Request-body
|요청|값|설명|
|:---|---:|:---:|
|id|4|has-label의 ID|
|issueId|3|변경할issue id|
|labelId|5|변경할 label id|


## Request 예시
```json
//Put Method
http://115.85.181.19:3000/has-label
```

## Response (성공)
- 어떤값을 변경하는데 성공하면 1을 반환
- 존재하지 않는 id라면 0을 반환

```json
{
    "result": 1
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

# has_Label delete : /has-label (Delete Method)

## Request-Header
|요청|값|설명|
|:---|---:|:---:|
|Authorization|token|서버에서 전달된 token(string)|


## Request-body
|요청|값|설명|
|:---|---:|:---:|
|id|[3,4]|has-label의 ID List|


## Request 예시
```json
//Delete Method
http://115.85.181.19:3000/has-label
```

## Response (성공)
- id값이 유효하면 성공
- 어떤값을 지워도 성공하면 1을 반환
- 존재하지 않는 id라면 0을 반환

```json
{
    "result": 1
}
```

## Response (실패) - 공통


```json
{
    "result": false
}
```