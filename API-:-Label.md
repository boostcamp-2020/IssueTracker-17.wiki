# Label Get : /label/:id? (Get Method)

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
http://115.85.181.19:3000/label/4
```

## Response (성공)
- url에 id 값이 있으면 특정 label을 반환
- url에 id 값이 없으면 모든 label List를 반환
    - storeCount : 거리 내의 모든 상점 수
    - couponCount : 쿠폰의 수
    - stampCount : 스탬프의 수

```json
{
    "result": [
        {
            "id": 1,
            "title": "Back-End",
            "contents": "BackEndLabel",
            "color": "#00FF00"
        },
        {
            "id": 2,
            "title": "Front-End",
            "contents": "FrontEndLabel",
            "color": "#FF0000"
        },
        {
            "id": 3,
            "title": "IOS",
            "contents": "IOSLabel",
            "color": "#0000FF"
        },
        {
            "id": 4,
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

# Label insert : /label (Post Method)

## Request-Header
|요청|값|설명|
|:---|---:|:---:|
|Authorization|token|서버에서 전달된 token(string)|


## Request-body
|요청|값|설명|
|:---|---:|:---:|
|title|'1주차'|라벨의 제목|
|contents|'1주차 라벨'|라벨의 내용|
|color|'#11FF22'|라벨의 색상|


## Request 예시
```json
//Post Method
http://115.85.181.19:3000/label
```

## Response (성공)
- req.body의 값들이 유효하면 성공.
- insert한 라벨의 속성들을 반환.


```json
{
    "result": {
        "id": 5,
        "title": "IOS",
        "contents": "IOS Label",
        "color": "#FF0033"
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

# Label update : /label (Put Method)

## Request-Header
|요청|값|설명|
|:---|---:|:---:|
|Authorization|token|서버에서 전달된 token(string)|


## Request-body
|요청|값|설명|
|:---|---:|:---:|
|id|4|라벨의 ID|
|title|'1주차'|라벨의 제목|
|contents|'1주차 라벨'|라벨의 내용|
|color|'#11FF22'|라벨의 색상|


## Request 예시
```json
//Put Method
http://115.85.181.19:3000/label
```

## Response (성공)
- req.body의 값들이 유효하면 성공.
- insert한 라벨의 속성들을 반환.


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

# Label delete : /label (Delete Method)

## Request-Header
|요청|값|설명|
|:---|---:|:---:|
|Authorization|token|서버에서 전달된 token(string)|


## Request-body
|요청|값|설명|
|:---|---:|:---:|
|id|4|라벨의 ID|


## Request 예시
```json
//Delete Method
http://115.85.181.19:3000/label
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