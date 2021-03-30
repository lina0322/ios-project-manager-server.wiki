# Project Manager API Documentation 목차

### [1. 할 일 목록 조회](#할-일-목록-조회)

### [2. 할 일 등록](#할-일-등록)

### [3. 할 일 수정](#할-일-수정)

### [4. 할 일 삭제](#할-일-삭제)

### [5. API 응답 객체 예시](#API-응답-객체-예시)



## 할 일 목록 조회

- HTTP METHOD: GET

- Example) {baseURL}/list

- Request Body - NOT Required

- Response Body 

  - Content-Type: application-json

    | Key   | Type   | Requirement | Description   |
    | ----- | ------ | ----------- | ------------- |
    | items | [Item] | required    | array of item |

## 할 일 등록

- HTTP METHOD: POST
- Example) {baseURL}/item

- Request Body 

  - Content-Type: application-json

    | Key             | Type   | Requirement | Description             |
    | --------------- | ------ | ----------- | ----------------------- |
    | title           | String | required    | title of item           |
    | description     | String | required    | description of item     |
    | due_date        | Number | required    | UNIX Timestamp          |
    | progress_status | String | required    | progress status of item |

    

- Response Body

  - Content-Type: application-json

    | Key             | Type   | Description                 |
    | --------------- | ------ | --------------------------- |
    | identifier      | Number | identifier of item resource |
    | title           | String | title of item               |
    | description     | String | description of item         |
    | due_date        | Number | UNIX Timestamp              |
    | progress_status | String | progress status of item     |
    | last_updated    | Number | UNIX Timestamp              |

## 할 일 수정

- HTTP METHOD: PATCH
- Example) {baseURL}/item/{identifier}

- Request Body 

  - Content-Type: application-json

    | Key             | Type   | Requirement | Description             |
    | --------------- | ------ | ----------- | ----------------------- |
    | title           | String | optional    | title of item           |
    | description     | String | optional    | description of item     |
    | due_date        | Number | optional    | UNIX Timestamp          |
    | progress_status | String | optional    | progress status of item |

    

- Response Body

  - Content-Type: application-json

    | Key             | Type   | Description                 |
    | --------------- | ------ | --------------------------- |
    | identifier      | Number | identifier of item resource |
    | title           | String | title of item               |
    | description     | String | description of item         |
    | due_date        | Number | UNIX Timestamp              |
    | progress_status | String | progress status of item     |
    | last_updated    | Number | UNIX Timestamp              |

## 할 일 삭제

- HTTP METHOD: DELETE
- Example) {baseURL}/item/{identifier}

- Request Body 

  - Content-Type: application-json

    | Key        | Type   | Description                 |
    | ---------- | ------ | --------------------------- |
    | identifier | Number | identifier of item resource |

- Response Body

  | Key             | Type   | Description                 |
  | --------------- | ------ | --------------------------- |
  | identifier      | Number | identifier of item resource |
  | title           | String | title of item               |
  | description     | String | description of item         |
  | due_date        | Number | UNIX Timestamp              |
  | progress_status | String | progress status of item     |
  | last_updated    | Number | UNIX Timestamp              |



## API 응답 객체 예시

```json
{
  "items": [
    {
      	"identifier": 1
        "title" : "해야할 일",
        "description" : "해야할 일 해야할 일 해야할 일",
      	"due_date" : 1621301220
        "progress_status" : "TODO",
        "last_updated": 1621301220,
    },
    {
      	"identifier": 2
        "title" : "하고있는 일",
        "description" : "하고있는 일 하고있는 일 하고있는 일",
      	"due_date" : 1621301220
        "progress_status" : "DOING",
        "last_updated": 1621301220,
    },
    {
      	"identifier": 3
        "title" : "완료한 일",
        "description" : "완료한 일 완료한 일 완료한 일",
      	"due_date" : 1621301220
        "progress_status" : "DONE",
        "last_updated": 1621301220,
    },
	]
}

```

