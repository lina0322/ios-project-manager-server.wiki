# API Document
> base_url: 아직 정해지지 않음!
>> 1. [GET - 할 일 가져오기](#GET---할-일-가져오기)  
>> 2. [POST - 할 일 저장하기](#POST---할-일-저장하기) 
>> 3. [PUT - 할 일 수정하기1](#PUT---할-일-수정하기1) 
>> 3. [PATCH - 할 일 수정하기2](#PATCH---할-일-수정하기2) 
>> 4. [DELETE - 할 일 삭제하기](#DELETE---할-일-삭제하기) 

</br>

## GET - 할 일 가져오기
> Path: /things  
> HTTP Status Success Code: 200  
> HTTP Status Error Code: 400

### Response
|Key|Type|Description|
|--|--|--|
|state|String|할 일 상태|
|list|Object Array|할 일 목록|
|-|-|-|
|id|Number|할 일 고유 id 값|
|title|String|할 일 제목|
|body|String|할 일 내용(1000자 이내)|
|deadline|Number|할 일 기한(unix_timestamp)|
|last_modified|Number|마지막으로 수정된 날짜(unix_timestamp)|

#### Success sample
```json
json
```
#### Error sample
```json
json
```

## POST - 할 일 저장하기
> Path: /thing  
> HTTP Status Success Code: 200  
> HTTP Status Error Code: 400

### Request
|Key|Type|Description|
|--|--|--|
|ㅎㅎ|ㅎㅎ|작업중|
|ㅎㅎ|ㅎㅎ|작업중|

#### Request sample
```json
json
```

### Response
|Key|Type|Description|
|--|--|--|
|ㅎㅎ|ㅎㅎ|작업중|
|ㅎㅎ|ㅎㅎ|작업중|

#### Success sample
```json
json
```
#### Error sample
```json
json
```

## PUT - 할 일 수정하기1
> Path: /thing/:id  
> HTTP Status Success Code: 200  
> HTTP Status Error Code: 400

### Request
|Key|Type|Description|
|--|--|--|
|ㅎㅎ|ㅎㅎ|작업중|
|ㅎㅎ|ㅎㅎ|작업중|

#### Request sample
```json
json
```

### Response
|Key|Type|Description|
|--|--|--|
|ㅎㅎ|ㅎㅎ|작업중|
|ㅎㅎ|ㅎㅎ|작업중|

#### Success sample
```json
json
```
#### Error sample
```json
json
```


## PATCH - 할 일 수정하기2
> Path: /thing/:id  
> HTTP Status Success Code: 200  
> HTTP Status Error Code: 400

### Request
|Key|Type|Description|
|--|--|--|
|ㅎㅎ|ㅎㅎ|작업중|
|ㅎㅎ|ㅎㅎ|작업중|

#### Request sample
```json
json
```

### Response
|Key|Type|Description|
|--|--|--|
|ㅎㅎ|ㅎㅎ|작업중|
|ㅎㅎ|ㅎㅎ|작업중|

#### Success sample
```json
json
```
#### Error sample
```json
json
```


## DELETE - 할 일 삭제하기
> Path: /thing/:id  
> HTTP Status Success Code: 200  
> HTTP Status Error Code: 400

### Response
|Key|Type|Description|
|--|--|--|
|ㅎㅎ|ㅎㅎ|작업중|

#### Success sample
```json
json
```
#### Error sample
```json
json
```
