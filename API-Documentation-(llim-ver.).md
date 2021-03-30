# API Document
> **base_url**: 아직 정해지지 않음!
>> 1. [GET - 할 일 목록 조회하기](#GET---할-일-목록-조회하기)  
>> 2. [POST - 할 일 저장하기](#POST---할-일-저장하기) 
>> 3. [PATCH - 할 일 수정하기](#PATCH---할-일-수정하기) 
>> 4. [DELETE - 할 일 삭제하기](#DELETE---할-일-삭제하기)  

</br>

## GET - 할 일 목록 조회하기
> Path: [base_url](#API-Document)/things  
> HTTP METHOD: GET  
> HTTP Status Success Code: 200  
> HTTP Status Error Code: 400  
> Content-Type: application-json  

### Request Body - NOT Required

### Response Body
|Key|Type|Description|
|--|--|--|
|state|String|할 일 상태|
|list|Object Array|할 일 목록|
|-|-|-|
|id|Number|할 일 고유 id 값|
|title|String|할 일 제목(500자 이내)|
|body|String|할 일 내용(1000자 이내)|
|state|String|할 일 상태|
|deadline|Number(Optional)|할 일 기한(unix_timestamp)|
|last_modified|Number|마지막으로 수정된 날짜(unix_timestamp)|

#### Success sample
```json
[
        {
            "state": "todo",
            "list": [
                {
                    "id": 1,
                    "title": "태태의 볼펜 똥 치우기",
                    "body": "태태의 볼펜이 똥을 너무 자주 많이 싸네...\n또 똥치워야겠다...",
                    "state": "todo",
                    "deadline": null,
                    "last_modified": 1611123563.719116
                },
                {
                    "id": 4,
                    "title": "일기쓰기",
                    "body": "난...ㄱㅏ끔...일ㄱㅣ를 쓴ㄷㅏ...",
                    "state": "todo",
                    "deadline": 1611193563.719116,
                    "last_modified": 1611123563.719116
                }
            ]
        },
        {
            "state": "doing",
            "list": [
                {
                    "id": 5,
                    "title": "라자냐 재료사러 가기",
                    "body": "라자냐면, 올리브유, 모짜렐라치즈, 살라미 또는 시판 햄, 가지, 양소이버섯, 다진마늘(1스푼), 양파(1/2개), 다진소고기(200g), 시판 토마토소스, 소금, 후추, 베샤멜소스 - 버터(40g), 밀가루(50g), 우유(250ml)",
                    "state": "doing",
                    "deadline": 1611123563.719116,
                    "last_modified": 1611121563.719116
                }
            ]
        },
        {
            "state": "done",
            "list": []
        }
]
```

## POST - 할 일 저장하기
> Path: [base_url](#API-Document)/thing  
> HTTP METHOD: POST  
> HTTP Status Success Code: 200  
> HTTP Status Error Code: 400  
> Content-Type: application-json  

### Request Body
|Key|Type|Requirement|Description|
|--|--|--|--|
|title|String|required|할 일 제목(500자 이내)|
|body|String|required|할 일 내용(1000자 이내)|
|state|String|required|할 일 상태|
|deadline|Number|Optional|할 일 기한(unix_timestamp)|

#### Request sample
```json
{
      "title": "TIL 작성하기",
      "body": "TIL을 작성하면\n오늘의 상큼한 마무리도 되고\n나중에 포트폴리오 용으로도 좋죠!",
      "state": "todo",
      "deadline": null
}
```

### Response Body
|Key|Type|Description|
|--|--|--|
|id|Number|할 일 고유 id 값|
|title|String|할 일 제목(500자 이내)|
|body|String|할 일 내용(1000자 이내)|
|state|String|할 일 상태|
|deadline|Number(Optional)|할 일 기한(unix_timestamp)|
|last_modified|Number|마지막으로 수정된 날짜(unix_timestamp)|

#### Success sample
```json
{
      "id": 3,
      "title": "TIL 작성하기",
      "body": "TIL을 작성하면\n오늘의 상큼한 마무리도 되고\n나중에 포트폴리오 용으로도 좋죠!",
      "deadline": null,
      "state": "todo",
      "last_modified": 1611121563.719116
}
```

#### Error sample
```json
{
      "error": "post 실패."
}
```


## PATCH - 할 일 수정하기
> Path: [base_url](#API-Document)/thing/:id  
> HTTP METHOD: PATCH  
> HTTP Status Success Code: 200  
> HTTP Status Error Code: 400  
> Content-Type: application-json  

### Request Body
|Key|Type|Requirement|Description|
|--|--|--|--|
|title|String|Optional|할 일 제목(500자 이내)|
|body|String|Optional|할 일 내용(1000자 이내)|
|state|String|Optional|할 일 상태|
|deadline|Number|Optional|할 일 기한(unix_timestamp)|

#### Request sample
```json
{
      "title":  null,
      "body": "TIL을 작성하면\n오늘의 상큼한 마무리도 되고\n나중에 포트폴리오 용으로도 좋죠!",
      "state": null,
      "deadline": null
}
```

### Response Body
|Key|Type|Description|
|--|--|--|
|id|Number|할 일 고유 id 값|
|title|String|할 일 제목(500자 이내)|
|body|String|할 일 내용(1000자 이내)|
|state|String|할 일 상태|
|deadline|Number(Optional)|할 일 기한(unix_timestamp)|
|last_modified|Number|마지막으로 수정된 날짜(unix_timestamp)|

#### Success sample
```json
{
      "id": 3,
      "title": "TIL 작성하기",
      "body": "TIL을 작성하면\n오늘의 상큼한 마무리도 되고\n나중에 포트폴리오 용으로도 좋죠!",
      "state": "todo",
      "deadline": null,
      "last_modified": 1611121563.719116
}
```

#### Error sample
```json
{
      "error": "patch 실패."
}
```


## DELETE - 할 일 삭제하기
> Path: [base_url](#API-Document)/thing/:id  
> HTTP METHOD: DELETE    
> HTTP Status Success Code: 200  
> HTTP Status Error Code: 400  
> Content-Type: application-json  

### Request Body - NOT Required

### Response Body
|Key|Type|Description|
|--|--|--|
|id|Number|할 일 고유 id 값|
|title|String|할 일 제목(500자 이내)|
|body|String|할 일 내용(1000자 이내)|
|state|String|할 일 상태|
|deadline|Number(Optional)|할 일 기한(unix_timestamp)|
|last_modified|Number|마지막으로 수정된 날짜(unix_timestamp)|

#### Success sample
```json
{
      "id": 3,
      "title": "TIL 작성하기",
      "body": "TIL을 작성하면\n오늘의 상큼한 마무리도 되고\n나중에 포트폴리오 용으로도 좋죠!",
      "state": "todo",
      "deadline": null,
      "last_modified": 1611121563.719116
}
```

#### Error sample
```json
{
      "error": "delete 실패."
}
```



<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>

>> 6. [ERROR 정리](#ERROR-정리)

## ERROR 정리
|Key|Type|Description|
|--|--|--|
|error|String|에러 내용|

- error mock data
```json
{
      "error": "mock data 오류입니다."
}
```

- post error
```json
{
      "error": "post 실패."
}
```

- patch error
```json
{
      "error": "patch 실패."
}
```

- delete error
```json
{
      "error": "delete 실패."
}
```

고민!
- things/todo
- things/doing
- things/done

세부적인 error 경우와 state code

에러 내용	HTTP status code
유효하지 않은 요청할 경우	400 Bad Request
유효하지 않은 페이지를 요청할 경우	404 Not Found
허용하지 않은 메서드를 요청할 경우	405 Method Not Allowed
요청 시간 아웃	408 Request Timeout

삭제 성공 204 No Content?
실패 (유효하지 않은 id 값) 404 Not Found
400 Bad Request 수정 실패(title 500자 이상, body1000자 이상 등)
    "error": "Not Found"  
    "error": "제목이 필요합니다."  
    "error": "제목은 500자를 초과할 수 없습니다."  
    "error": "내용은 1000자를 초과할 수 없습니다."  
    "error": "현재 상태 오류"




## PUT - 할 일 수정하기1
> Path: [base_url](#API-Document)/thing/:id  
> HTTP Status Success Code: 200  
> HTTP Status Error Code: 400

### Request
|Key|Type|Description|
|--|--|--|
|title|String|할 일 제목(500자 이내)|
|body|String|할 일 내용(1000자 이내)|
|deadline|Number(Optional)|할 일 기한(unix_timestamp)|

#### Request sample
```json
{
      "title": "TIL 작성하기",
      "body": "TIL을 작성하면\n오늘의 상큼한 마무리도 되고\n나중에 포트폴리오 용으로도 좋죠!",
      "state": "doing",
      "deadline": null
}
```

### Response
|Key|Type|Description|
|--|--|--|
|id|Number|할 일 고유 id 값|
|title|String|할 일 제목(500자 이내)|
|body|String|할 일 내용(1000자 이내)|
|deadline|Number(Optional)|할 일 기한(unix_timestamp)|
|last_modified|Number|마지막으로 수정된 날짜(unix_timestamp)|

#### Success sample
```json
{
      "id": 3,
      "title": "TIL 작성하기",
      "body": "TIL을 작성하면\n오늘의 상큼한 마무리도 되고\n나중에 포트폴리오 용으로도 좋죠!",
      "state": "doing",
      "deadline": null,
      "last_modified": 1611121563.719116
}
```

#### Error sample
```json
{
      "error": "put 실패."
}
```
