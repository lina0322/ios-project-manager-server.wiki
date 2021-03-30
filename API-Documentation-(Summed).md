# Project Manager API Documentation
- base_url : 

## 목차
1. [할 일 목록 조회](#할-일-목록-조회)

2. [할 일 등록](#할-일-등록)

3. [할 일 수정](#할-일-수정)

4. [할 일 삭제](#할-일-삭제)

5. [API 응답 객체 예시](#API-응답-객체-예시)

## 할 일 목록 조회

- HTTP METHOD: GET

- Path: {[base_url](#Project-Manage-API-Document)}/list

- Request Body - NOT Required

- Response Body

  - Content-Type: application-json

  - case1

    | Key           | Type             | Description                            |
    | ------------- | ---------------- | -------------------------------------- |
    | items         | Object Array     | 할 일의 상태별로 분리한 목록 묶음      |
    | state         | String           | 할 일 상태                             |
    | list          | Object Array     | 할 일 목록                             |
    | -             | -                | -                                      |
    | identifier    | Number           | 할 일 고유 id 값                       |
    | title         | String           | 할 일 제목(500자 이내)                 |
    | body          | String           | 할 일 내용(1000자 이내)                |
    | deadline      | Number(Optional) | 할 일 기한(unix_timestamp)             |
    | last_modified | Number           | 마지막으로 수정된 날짜(unix_timestamp) |

  - case2

    | Key           | Type             | Description                            |
    | ------------- | ---------------- | -------------------------------------- |
    | items         | Object Array     | 할 일 목록                             |
    | -             | -                | -                                      |
    | identifier    | Number           | 할 일 고유 id 값                       |
    | title         | String           | 할 일 제목(500자 이내)                 |
    | body          | String           | 할 일 내용(1000자 이내)                |
    | state         | String           | 할 일 상태                             |
    | deadline      | Number(Optional) | 할 일 기한(unix_timestamp)             |
    | last_modified | Number           | 마지막으로 수정된 날짜(unix_timestamp) |

  

  

  - Success sample case 1: state별로 분리한 배열 방식 [("state" = "todo" 인 case), ("state" = "doing" 인 case), ("state" = "done" 인 case)]

    ```json
    {
    	"items": [
            {
                "state": "todo",
                "list": [
                    {
                        "identifier": 1,
                        "title": "태태의 볼펜 똥 치우기",
                        "body": "태태의 볼펜이 똥을 너무 자주 많이 싸네...\n또 똥치워야겠다...",
                        "deadline": null,
                        "last_modified": 1611123563.719116
                    },
                    {
                        "id": 4,
                        "title": "일기쓰기",
                        "body": "난...ㄱㅏ끔...일ㄱㅣ를 쓴ㄷㅏ...",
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
    }
    ```

  - Success sample case 2: state별로 분리x, 여러 state의 item들의 배열

    ```json
    {
      "items": [
        {
            "identifier": 1,
            "title": "태태의 볼펜 똥 치우기",
            "body": "태태의 볼펜이 똥을 너무 자주 많이 싸네...\n또 똥치워야겠다...",
            "deadline": null,
            "last_modified": 1611123563.719116,
            "state": "TODO",
            "last_modified": 1621301220
        },
        {
            "identifier": 5,
            "title": "라자냐 재료사러 가기",
            "body": "라자냐면, 올리브유, 모짜렐라치즈, 살라미 또는 시판 햄, 가지, 양소이버섯, 다진마늘(1스푼), 양파(1/2개), 다진소고기(200g), 시판 토마토소스, 소금, 후추, 베샤멜소스 - 버터(40g), 밀가루(50g), 우유(250ml)",
            "deadline": 1611123563.719116,
            "state": "DOING",
            "last_modified": 1611121563.719116
        },
        {
            "identifier": 4,
            "title": "일기쓰기",
            "body": "난...ㄱㅏ끔...일ㄱㅣ를 쓴ㄷㅏ...",
            "deadline": 1611193563.719116,
            "state": "DONE",
            "last_modified": 1611123563.719116,
        }
    	]
    }
    ```

    

## 할 일 등록

- HTTP METHOD: POST

- Path: {[base_url](#Project-Manage-API-Document)}/item

- Request Body

  - Content-Type: application-json

    | Key      | Type   | Requirement | Description                |
    | -------- | ------ | ----------- | -------------------------- |
    | title    | String | required    | 할 일 제목(500자 이내)     |
    | body     | String | required    | 할 일 내용(1000자 이내)    |
    | state    | String | required    | 할 일 상태                 |
    | deadline | Number | optional    | 할 일 기한(unix_timestamp) |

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

  - Content-Type: application-json

    | Key           | Type             | Description                            |
    | ------------- | ---------------- | -------------------------------------- |
    | identifier    | Number           | 할 일 고유 id 값                       |
    | title         | String           | 할 일 제목(500자 이내)                 |
    | body          | String           | 할 일 내용(1000자 이내)                |
    | deadline      | Number(Optional) | 할 일 기한(unix_timestamp)             |
    | state         | String           | 할 일 상태                             |
    | last_modified | Number           | 마지막으로 수정된 날짜(unix_timestamp) |


  - Success sample

    ```json
    {
          "identifier": 3,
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

- Request Body

  - Content-Type: application-json

    | Key      | Type   | Requirement | Description                |
    | -------- | ------ | ----------- | -------------------------- |
    | title    | String | optional    | 할 일 제목(500자 이내)     |
    | body     | String | optional    | 할 일 내용(1000자 이내)    |
    | state    | String | optional    | 할 일 상태                 |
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

  - Content-Type: application-json

    | Key           | Type             | Description                            |
    | ------------- | ---------------- | -------------------------------------- |
    | identifier    | Number           | 할 일 고유 id 값                       |
    | title         | String           | 할 일 제목(500자 이내)                 |
    | body          | String           | 할 일 내용(1000자 이내)                |
    | deadline      | Number(Optional) | 할 일 기한(unix_timestamp)             |
    | state         | String           | 할 일 상태                             |
    | last_modified | Number           | 마지막으로 수정된 날짜(unix_timestamp) |


  - Success sample

    ```json
    {
          "identifier": 3,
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

- Request Body - NOT Required

- Response Body

  - Content-Type: application-json

    | Key           | Type             | Description                            |
    | ------------- | ---------------- | -------------------------------------- |
    | identifier    | Number           | 할 일 고유 id 값                       |
    | title         | String           | 할 일 제목(500자 이내)                 |
    | body          | String           | 할 일 내용(1000자 이내)                |
    | deadline      | Number(Optional) | 할 일 기한(unix_timestamp)             |
    | state         | String           | 할 일 상태                             |
    | last_modified | Number           | 마지막으로 수정된 날짜(unix_timestamp) |

  - Success sample

    ```json
    {
          "identifier": 3,
          "title": "TIL 작성하기",
          "body": "TIL을 작성하면\n오늘의 상큼한 마무리도 되고\n나중에 포트폴리오 용으로도 좋죠!",
          "state": "todo",
          "deadline": null,
          "last_modified": 1611121563.719116
    }
    ```