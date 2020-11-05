# issue Get : /issue/:issue_id? (Get Method)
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
/issue/{issue_id}

```

## Response (성공)
- url에 issue_id 값이 있으면 특정 issue 반환
- url에 issue_id 값이  없으면 모든 issue List를 반환


id: issue의 id
- id: issue id
- title: issue 제목
- created: issue 생성/수정된 시간
- contents: issue 내용
- status: open/closed 상태
- labels: 현재 issue에 달려있는 label 목록
- userName: issue 작성자 이름
- assignees: issue 담당자 정보
```json
{
    "result": [
        {
            "id": 3,
            "title": "Front-End Model구현을 해볼까 ",
            "status": 1,
            "contents": "Front-End Model을 구현해본다..",
            "created": "2020-10-28T17:50:30.000Z",
            "userName": "sunkest",
            "labels": [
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
            ],
            "assignees": [
                {
                    "id": 1,
                    "type": 1,
                    "identifier": "40164248",
                    "name": "sunkest",
                    "profile_url": "https://avatars3.githubusercontent.com/u/40164248?v=4"
                }
            ]
        },
        {
            "id": 4,
            "title": "Back-End Model구현을 해볼까 ",
            "status": 0,
            "contents": "Back-End Model을 구현해본다..",
            "created": "2020-10-28T17:50:30.000Z",
            "userName": "sunkest",
            "labels": [],
            "assignees": []
        },
        {
            "id": 5,
            "title": "Back-End Controller구현",
            "status": 0,
            "contents": "Back-End Controller을 구현한다",
            "created": "2020-10-29T00:00:00.000Z",
            "userName": "sunkest",
            "labels": [],
            "assignees": []
        },
        {
            "id": 6,
            "title": "Front-End Controller 수정2 ",
            "status": 1,
            "contents": "Front-End Controller을 수정한다2 ",
            "created": "2020-10-29T07:30:33.000Z",
            "userName": "sunkest",
            "labels": [],
            "assignees": []
        },
        {
            "id": 8,
            "title": "api refactroing",
            "status": 0,
            "contents": "rest api 호출방식 변",
            "created": "2020-11-04T15:45:33.000Z",
            "userName": "NukeStorm",
            "labels": [],
            "assignees": []
        },
        {
            "id": 9,
            "title": "api refactroing",
            "status": 0,
            "contents": "rest api 호출방식 변",
            "created": "2020-11-04T15:45:33.000Z",
            "userName": "NukeStorm",
            "labels": [],
            "assignees": []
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



# issue Get : /issue?param=value&param2=val2&...(Get Method)
## issue 목록 필터링
기존 issue get 에 query parameter 추가하면 조건 필터링 가능  

/issue GET 호출시 /issue?status=1&mention=1 과 같이 query string을 붙여서 보내면 조건 필터링이 적용된 issue 목록 반환





## Query Params(필터링 조건 parameter)
|요청|값|설명|
|:---|---:|:---:|
|status|Integer|issue open/close 상태|
|mention|Integer| issue에 comment 남긴 user id (userid가 comment 남긴 issue만 선택)|
|author|Integer|issue 작성자 user_id |
|labels|Integer|issue의 label id|
|milestone|Integer|해당 issue가 속한 milestone id|
|asignee|Integer|user id에게 할당된 issue만 선택|


## Request 예시
label 여러개 선택시 : /issue?labels=1&labels=2&labels=3
```json
//Get Method
/issue?status=1&labels=1&labels=2

```

## Response (성공)
- req.body의 값들이 유효하면 성공.
- 필터링된 issue 목록 반환 
```json
{
    "result": [
        {
            "id": 3,
            "title": "Front-End Model구현을 해볼까 ",
            "status": 1,
            "contents": "Front-End Model을 구현해본다..",
            "created": "2020-10-28T17:50:30.000Z",
            "userName": "sunkest",
            "labels": [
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
                }
            ],
            "assignees": [
                {
                    "id": 1,
                    "type": 1,
                    "identifier": "40164248",
                    "name": "sunkest",
                    "profile_url": "https://avatars3.githubusercontent.com/u/40164248?v=4"
                }
            ]
        }
    ]
}

```


<br>

<br>

<br>




# issue insert : /issue (Post Method)

## Request-Header
|요청|값|설명|
|:---|---:|:---:|
|Authorization|token|서버에서 전달된 token(string)|


## Request-body
|요청|값|설명|
|:---|---:|:---:|
|userId|Integer|issue 작성자 id|
|title| String|issue 제목|
|contentes| String|issue 내용|
|created|String(YY-MM-DD HH:MM:SS)|issue 작성시간|
|milestoneId|Integer/Null|issue가 속한 milestoneId|

## Request 예시
```json
//Post Method
/issue
```

## Response (성공)
- req.body의 값들이 유효하면 성공.
- 입력된 issue id 값 반환
{
    "result": true,
    "id": 10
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

# issue update : /issue (Put Method)

## Request-Header
|요청|값|설명|
|:---|---:|:---:|
|Authorization|token|서버에서 전달된 token(string)|


## Request-body
|요청|값|설명|
|:---|---:|:---:|
|id|Integer|issue id|
|title| String|issue 제목|
|contentes| String|issue 내용|
|created|String(YY-MM-DD HH:MM:SS)|issue 수정시간|
|milestoneId|Integer/Null|issue가 속한 milestoneId|
|status|Integer|issue가 open/close 상태 |

## Request 예시
```json
//Put Method
/issue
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

# issue delete : /issue (Delete Method)

## Request-Header
|요청|값|설명|
|:---|---:|:---:|
|Authorization|token|서버에서 전달된 token(string)|


## Request-body
|요청|값|설명|
|:---|---:|:---:|
|id|Integer|issue ID|


## Request 예시
```json
// Dlete Method
/issue
```

## Response (성공)
- 삭제 성공시 1, 삭제할 id의 issue가 없으면 0반환 


```json
{
    "result": 1
}
```

## Response (실패) - 공통
- 실패시 false 반환

```json
{
    "result": false
}
```