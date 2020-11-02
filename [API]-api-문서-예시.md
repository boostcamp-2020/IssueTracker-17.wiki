# API : 로그인 수행을 하는 api입니다.(예시) /api/login (get)

## Request-Header
|요청|값|설명|
|:---|---:|:---:|
|Authorization|token|서버에서 전달된 token(string)|
|왼쪽정렬|오른쪽정렬|중앙정렬|
|왼쪽정렬|오른쪽정렬|중앙정렬|

## Request-body
|요청|값|설명|
|:---|---:|:---:|
|label|10|라벨의 id|
|num2|20|중앙정렬|
|왼쪽정렬|오른쪽정렬|중앙정렬|

## Request 예시
```json
//거리순
https://URL/api/main/nearby?latitude=37.35&longitude=127.74&radius=10000
```

## Response (성공)
- token이 없는 유저 - 거리 내의 모든 상점의 수, 스탬프의 수는 0, 쿠폰은 공용 쿠폰의 수만 반환한다.
    - storeCount : 거리 내의 모든 상점 수
    - couponCount : 쿠폰의 수
    - stampCount : 스탬프의 수

```jsx
{
    "success": true,
    "msg": "성공",
    "data": [
        [
            {
                "storeCount": 3
            }
        ],
        [
            {
                "couponCount": 2
            }
        ],
        [
            {
                "stampSum": null
            }
        ]
    ]
}
```

- token이 있는 유저
    - 2번 스토어를 black 처리한 유저

```jsx
{
    "success": true,
    "msg": "성공",
    "data": [
        [
            {
                "storeCount": 2
            }
        ],
        [
            {
                "couponCount": 3
            }
        ],
        [
            {
                "stampSum": "11"
            }
        ]
    ]
}
```
## Response (실패) - 공통