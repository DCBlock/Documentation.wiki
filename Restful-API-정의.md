## API Version
* API Version은 Request Header에 Accept에 다음과 같이 설정한다.
```
Accept: application/vnd.digicap.v1+json
```

## API URL 구조
* Caffe Server API URL 구조는 IP:PORT/api/caffe/{상세URL} 이다.
```
http://IP:PORT/api/caffe
```

## API 에러
* 제공하는 모든 API의 HTTP Status 200이면 성공이다. 
* API의 Response Http Status가 200이면 각각의 API에서 정의된 응답이 json 형태로 전달된다.
* Http Status 200을 제외한 3xx, 4xx, 5xx 에러는 아래와 같이 전달된다.

Name  |type  |Description
------|------|-----------
code  |int   |Reservd. 서버 확장에 필요하면 사용. 현재는 HTTP STATUS가 전달됨. 
reason|string|에러 이유.

```json
{
    "code": 500,
    "reason": "unknown exception"
}
```

## API 목록
* Cafe에서 필요한 API
  * [메뉴 목록 조회](https://github.com/dcblock/wiki/wiki/Restful-API-%EC%A0%95%EC%9D%98#%EB%A9%94%EB%89%B4-%EB%AA%A9%EB%A1%9D-%EC%A1%B0%ED%9A%8C)
  * [사용자 정보 조회](https://github.com/dcblock/wiki/wiki/Restful-API-%EC%A0%95%EC%9D%98#%EC%82%AC%EC%9A%A9%EC%9E%90-%EC%A0%95%EB%B3%B4-%EC%A1%B0%ED%9A%8C)
  * [영수증 번호 요청](http://github.com/dcblock/wiki/wiki/)
  * [사용자 이용 내역 조회](https://github.com/dcblock/wiki/wiki/Restful-API-%EC%A0%95%EC%9D%98#%EC%82%AC%EC%9A%A9%EC%9E%90-%EC%9D%B4%EC%9A%A9-%EB%82%B4%EC%97%AD-%EC%A1%B0%ED%9A%8C)
  * [구매 요청](https://github.com/dcblock/wiki/wiki/Restful-API-%EC%A0%95%EC%9D%98#%EA%B5%AC%EB%A7%A4-%EC%9A%94%EC%B2%AD)
  * [구매 취소 요청](https://github.com/dcblock/wiki/wiki/Restful-API-%EC%A0%95%EC%9D%98#%EA%B5%AC%EB%A7%A4-%EC%B7%A8%EC%86%8C-%EC%9A%94%EC%B2%AD)
  * [구매 취소 승인]
* 경영지원실용 백오피스 API
  * [카테고리 목록 조회](https://github.com/dcblock/wiki/wiki/Restful-API-%EC%A0%95%EC%9D%98#%EC%B9%B4%ED%85%8C%EA%B3%A0%EB%A6%AC-%EB%AA%A9%EB%A1%9D-%EC%A1%B0%ED%9A%8C)
  * [카테고리 등록, 업데이트](https://github.com/dcblock/wiki/wiki/Restful-API-%EC%A0%95%EC%9D%98#%EC%B9%B4%ED%85%8C%EA%B3%A0%EB%A6%AC-%EB%93%B1%EB%A1%9D-%EC%97%85%EB%8D%B0%EC%9D%B4%ED%8A%B8)
  * [카테고리 삭제](https://github.com/dcblock/wiki/wiki/Restful-API-%EC%A0%95%EC%9D%98#%EC%B9%B4%ED%85%8C%EA%B3%A0%EB%A6%AC-%EB%AA%A9%EB%A1%9D-%EC%82%AD%EC%A0%9C)
  * 메뉴 등록, 업데이트
  * 메뉴 삭제
  * 사용자 등록 (RF CARD ID, Name, E-Mail)
  * 사용자 정보 업데이트(예를 들어 퇴사, RFID 변경 등)

### 메뉴 목록 조회
카페에서 제공하는 모든 메뉴의 목록을 조회한다.
```
GET /menus
```

#### Parameter
Name|Type|Description
----|------|----------- 

#### Response Example
```json
{
  "Coffee": [
    {
      "category": 100,
      "code": 1,
      "name_en": "americano",
      "name_kr": "아메리카노",
      "price": 2500,
      "dc_digicap": 1500,
      "dc_covision": 0
    },
    {
      "category": 100,
      "code": 1,
      "name_en": "latte",
      "name_kr": "라떼",
      "price": 2500,
      "dc_digicap": 1500,
      "dc_covision": 0
    }
  ],
  "Tea": [
    {
      "category": 100,
      "code": 1,
      "name_en": "Green Tea",
      "name_kr": "녹차",
      "price": 2500,
      "dc_digicap": 1500,
      "dc_covision": 0
    },
    {
      "category": 100,
      "code": 1,
      "name_en": "Luisbos",
      "name_kr": "루이보스",
      "price": 2500,
      "dc_digicap": 1500,
      "dc_covision": 0
    }
  ]
}
```

### 사용자 정보 조회
사용자의 정보를 조회한다.
```
GET /users
```
#### Parameter
필수 파라미터 중에 한개만 사용.

**Name**|**Type**|**Description**
--------|--------|---------------
`rfid` | string | **필수**. 검색하려는 사용자의 rfid
`email` | string | **필수**. 검색하려는 사용자의 email

#### Example
rfid가 `1234567890` 사용자를 조회하는 URL은 다음과 같다.
```
http://IP:PORT/api/caffe/users?rfid=Hash(1234567890)
```
email이 hong@digicap.com 사용자를 조회하는 URL은 다음과 같다.
```
http://IP:PORT/api/caffe/users?email=hong@digicap.com
```
#### Response Example
```json
{
  "index": 7,
  "name": "홍길동",
  "email": "hong@digicap.com",
  "company": "digicap",
  ~"rfid": Hash(1234567890),~
  "leave": false
}
```

### 영수증 번호 요청
구매를 위한 영수증 번호를 요청한다. 
```
POST /purchases/receipt/id
```

#### Request Body
```json
{
  "rfid": Hash(1234567890)
}
```
#### Response Body
```
{
  "receipt_id": "0001",
  "name": "홍길동",
  "date": "2018-11-12"
}
```

### 사용자 이용 내역 조회
사용자의 구매 목록을 요청한다.
```
GET /users/purchases?rfid={}&email={}&q=
```

### 구매 요청
사용자의 구매를 요청한다.
```
POST /users/purchases
```

### 구매 취소 요청
사용자의 구매 정보를 취소한다.
```
PATCH /users/purchases/{receipt_id}
```
#### Parameter
**Name**|**Type**|**Description**
--------|--------|---------------
`receipt_id` | `string` | **필수**. 구매 승인 시에 발급된 영수증 번호
#### Response Example
```json
{
  "purchases": [
  ]
}
```
### 카테고리 목록 조회
카테고리 목록을 조회한다.
```
GET /categories
```
#### Parameter
Name|Type|Description
----|------|----------- 

#### Response Body
```json
{
  "Category" : [ {
    "name" : "Coffee",
    "no" : 0,
    "code" : 100
  }, {
    "name" : "Tea",
    "no" : 0,
    "code" : 200
  }, {
    "name" : "Drink",
    "no" : 0,
    "code" : 300
  } ]
}
```
### 카테고리 등록, 업데이트
카테고리 등록 및 업데이트를 수행한다.

```
POST /categories
```

#### Request Body
```json
{
  "Category" : [ {
    "name" : "Coffee",
    "no" : 1,
    "code" : 100
  }, {
    "name" : "Tea",
    "no" : 2,
    "code" : 200
  }, {
    "name" : "Drink",
    "no" : 3,
    "code" : 300
  }, {
    "name" : "Ade",
    "no" : 4,
    "code" : 400
  } ]
}
```
#### Response Body
```
{
  "code" : 200,
  "reason" : "success"
}
```
### 카테고리 목록 삭제
카테고리 목록을 삭제한다.(주의! 카테고리 목록 삭제시, 해당하는 메뉴도 함께 삭제)
```
DELETE /categories/{code}
```
#### Parameter
Name|Type|Description
----|------|----------- 

#### Response Body
```json
{
  "code" : 200,
  "reason" : "success"
}
```