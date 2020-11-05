# Image Upload : /imageUpload (Post Method)

## Request-Header
|요청|값|설명|
|:---|---:|:---:|
|Authorization|token|서버에서 전달된 token(string)|


## Request-body
- Web의 경우 전달 Form Tag의 Input 의 Name = 'img' 로 설정하여 이미지와 함께 전달해야합니다.  
- IOS의 경우 KEY = 'img' 로 설정하여 보내줘야합니다.


## Request 예시
```json
//Post Method
http://115.85.181.19:3000/imageUpload
```

## Response (성공)

```json
{
    "result": "![test_1.jpg](http://115.85.181.19:3000/image/1604558739928.jpg)"
}
```

## Response (실패) - 공통

```json
{
    "result": false
}
```