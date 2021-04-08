# Project Manager API Documentation
- base_url : https://project-manager-llim.herokuapp.com

## 목차
1. [할 일 목록 조회](#할-일-목록-조회)

2. [할 일 등록](#할-일-등록)

3. [할 일 수정](#할-일-수정)

4. [할 일 삭제](#할-일-삭제)

5. [에러](#에러)


## 할 일 목록 조회

- HTTP METHOD: GET

- Path: {[base_url](#Project-Manage-API-Document)}/items

- Content-Type: application-json

- Request Body - NOT Required

- Response Body
   >  HTTP Status Success Code: 200

    | Key           | Type             | Description                            |
    | ------------- | ---------------- | -------------------------------------- |
    | state         | String           | 할 일 상태("todo", "doing", "done")   |
    | list          | Object Array     | 할 일 목록                             |
    | -             | -                | -                                      |
    | id            | Number           | 할 일 고유 id 값                       |
    | title         | String           | 할 일 제목(500자 이내)                 |
    | body          | String           | 할 일 내용(1000자 이내)                |
    | state         | String           | 할 일 상태("todo", "doing", "done")   |
    | deadline      | Number(Optional) | 할 일 기한(unix_timestamp)             |
    | last_modified | Number           | 마지막으로 수정된 날짜(unix_timestamp) |

  - Success sample 

    ```json
    [
            {
                "state": "todo",
                "list": [
                    {
                        "id": 1,
                        "title": "태태의 볼펜 똥 치우기",
                        "body": "태태의 볼펜이 똥을 너무 자주 많이 싸네...\n또 똥치워야겠다...",
                        "deadline": null,
                        "state": "todo",
                        "last_modified": 1611123563.719116
                    },
                    {
                        "id": 4,
                        "title": "일기쓰기",
                        "body": "난...ㄱㅏ끔...일ㄱㅣ를 쓴ㄷㅏ...",
                        "deadline": 1611193563.719116,
                        "state": "todo",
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
                        "deadline": 1611123563.719116,
                        "state": "doing",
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
    

## 할 일 등록

- HTTP METHOD: POST

- Path: {[base_url](#Project-Manage-API-Document)}/item

- Content-Type: application-json

- Request Body

    | Key      | Type   | Requirement | Description                |
    | -------- | ------ | ----------- | -------------------------- |
    | title    | String | required    | 할 일 제목(500자 이내)               |
    | body     | String | required    | 할 일 내용(1000자 이내)              |
    | state    | String | required    | 할 일 상태("todo", "doing", "done")|
    | deadline | Number | optional    | 할 일 기한(unix_timestamp)         |

  - Request sample

    ```json
    {
          "title": "TIL 작성하기",
          "body": "TIL을 작성하면\n오늘의 상큼한 마무리도 되고\n나중에 포트폴리오 용으로도 좋죠!",
          "state": "todo",
          "deadline": null
    }
    ```

- Response Body
   >  HTTP Status Success Code: 201

    | Key           | Type             | Description                            |
    | ------------- | ---------------- | -------------------------------------- |
    | id            | Number           | 할 일 고유 id 값                       |
    | title         | String           | 할 일 제목(500자 이내)                 |
    | body          | String           | 할 일 내용(1000자 이내)                |
    | deadline      | Number(Optional) | 할 일 기한(unix_timestamp)             |
    | state         | String           | 할 일 상태("todo", "doing", "done")    |
    | last_modified | Number           | 마지막으로 수정된 날짜(unix_timestamp) |


  - Success sample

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

    

## 할 일 수정

- HTTP METHOD: PATCH

- Path: {[base_url](#Project-Manage-API-Document)}/item/{identifier}

- Content-Type: application-json

- Request Body

    | Key      | Type   | Requirement | Description                |
    | -------- | ------ | ----------- | -------------------------- |
    | title    | String | optional    | 할 일 제목(500자 이내)     |
    | body     | String | optional    | 할 일 내용(1000자 이내)    |
    | state    | String | optional    | 할 일 상태("todo", "doing", "done")|
    | deadline | Number | optional    | 할 일 기한(unix_timestamp) |

  - Request sample

    ```json
    {
          "title": "TIL 작성하기",
          "body": "TIL을 작성하면\n오늘의 상큼한 마무리도 되고\n나중에 포트폴리오 용으로도 좋죠!",
          "state": "doing",
          "deadline": null
    }
    ```

   
- Response Body
   >  HTTP Status Success Code: 200

    | Key           | Type             | Description                            |
    | ------------- | ---------------- | -------------------------------------- |
    | id            | Number           | 할 일 고유 id 값                       |
    | title         | String           | 할 일 제목(500자 이내)                 |
    | body          | String           | 할 일 내용(1000자 이내)                |
    | deadline      | Number(Optional) | 할 일 기한(unix_timestamp)             |
    | state         | String           | 할 일 상태("todo", "doing", "done")     |
    | last_modified | Number           | 마지막으로 수정된 날짜(unix_timestamp) |


  - Success sample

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

    

## 할 일 삭제

- HTTP METHOD: DELETE

- Path: {[base_url](#Project-Manage-API-Document)}/item/{identifier}

- Content-Type: application-json

- Request Body - NOT Required

- Response Body
   >  HTTP Status Success Code: 200

    | Key           | Type             | Description                            |
    | ------------- | ---------------- | -------------------------------------- |
    | id            | Number           | 할 일 고유 id 값                       |
    | title         | String           | 할 일 제목(500자 이내)                 |
    | body          | String           | 할 일 내용(1000자 이내)                |
    | deadline      | Number(Optional) | 할 일 기한(unix_timestamp)             |
    | state         | String           | 할 일 상태("todo", "doing", "done")      |
    | last_modified | Number           | 마지막으로 수정된 날짜(unix_timestamp) |

  - Success sample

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



## 에러
- Response Body

     |Key|Type|Description|
     |--|--|--|
     |error|Bool|true - 에러가 발생했을때만 해당 reponse 전송됨|
     |reason|String|에러 내용|

- Error sample
     ```json
    {
          "error": true,
          "reason": "Unsupported Media Type"
    }
     ```

- reason 정리
     |Reason|Description|
     |--|--|
     |Unsupported Media Type|Content-Type이 application/json인 헤더가 필요함|
     |The given data was not valid JSON. for key |잘못된 JSON 형식임|
     |Not Found|주소가 잘못되었음(없는 id 포함)|
     |id is not a(n) Integer|id은(는) Integer 타입이어야 함|
     |title cannot be null|title은(는) null이 될 수 없음|
     |body cannot be null|body은(는) null이 될 수 없음|
     |state cannot be null|state은(는) null이 될 수 없음|
     |title is not a(n) String|title은(는) String 타입이어야 함|
     |body is not a(n) String|body은(는) String 타입이어야 함|
     |state is not a(n) String|state은(는) String 타입이어야 함|
     |deadline is not a(n) Double|deadline은(는) Double 타입이어야 함|
     |state is not todo, doing, or done|state는 todo, doing, done만 가능함|
     |title is required|title이(가) 존재해야함|
     |body is required|body이(가) 존재해야함|
     |state is required|state이(가) 존재해야함|
     |title is greater than maximum of 500 character(s)|title의 글자수는 500자 이하여야 함|
     |body is greater than maximum of 1000 character(s)|body의 글자수는 1000자 이하여야 함|
     |...|...|

     > 기술되지 않은 error가 존재할 수 있으며, 위와 마찬가지로 이유가 reason에 명시됨