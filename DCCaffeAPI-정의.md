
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
code  |int   |Reservd. 확장이 필요하면 사용, 현재는 HTTP STATUS가 전달 
reason|string|에러 이유

```json
{
    "code": 500,
    "reason": "unknown exception"
}
```

## API 목록
* Caffe(키오스크)에서 필요한 API
  * [메뉴 목록 조회](https://github.com/dcblock/wiki/wiki/Restful-API-%EC%A0%95%EC%9D%98#%EB%A9%94%EB%89%B4-%EB%AA%A9%EB%A1%9D-%EC%A1%B0%ED%9A%8C) ![](https://img.shields.io/badge/status-up-brightgreen.svg)
  * [영수증 번호 요청](https://github.com/dcblock/wiki/wiki/Restful-API-%EC%A0%95%EC%9D%98#%EC%98%81%EC%88%98%EC%A6%9D-%EB%B2%88%ED%98%B8-%EC%9A%94%EC%B2%AD) ![](https://img.shields.io/badge/status-up-brightgreen.svg)
  * [구매 요청](https://github.com/dcblock/wiki/wiki/Restful-API-%EC%A0%95%EC%9D%98#%EA%B5%AC%EB%A7%A4-%EC%9A%94%EC%B2%AD) ![](https://img.shields.io/badge/status-up-brightgreen.svg)
  * [구매 취소 요청](https://github.com/dcblock/wiki/wiki/Restful-API-%EC%A0%95%EC%9D%98#%EA%B5%AC%EB%A7%A4-%EC%B7%A8%EC%86%8C-%EC%9A%94%EC%B2%AD) ![](https://img.shields.io/badge/status-up-brightgreen.svg)
  * [구매 이용 내역 조회](https://github.com/dcblock/wiki/wiki/Restful-API-%EC%A0%95%EC%9D%98#%EC%82%AC%EC%9A%A9%EC%9E%90-%EC%9D%B4%EC%9A%A9-%EB%82%B4%EC%97%AD-%EC%A1%B0%ED%9A%8C) `GET /api/caffe/purchases/users?rfid=1234567890&q="검색조건이들어갈예정"`
  * [구매목록 URI 생성 요청](https://github.com/dcblock/wiki/wiki/Restful-API-%EC%A0%95%EC%9D%98#%EA%B5%AC%EB%A7%A4%EB%AA%A9%EB%A1%9D-uri-%EC%83%9D%EC%84%B1-%EC%9A%94%EC%B2%AD)
* 백오피스에서 필요한 Caffe API
  * [카테고리 조회](https://github.com/dcblock/wiki/wiki/Restful-API-%EC%A0%95%EC%9D%98#%EC%B9%B4%ED%85%8C%EA%B3%A0%EB%A6%AC-%EB%AA%A9%EB%A1%9D-%EC%A1%B0%ED%9A%8C) ![](https://img.shields.io/badge/status-up-brightgreen.svg)
  * Category Delete
  * Category Insert
  * Category Update
  * [Menu Delete](https://github.com/dcblock/wiki/wiki/DCCaffeAPI-%EC%A0%95%EC%9D%98#%EB%A9%94%EB%89%B4-%EC%82%AD%EC%A0%9C)
  * Menu Insert
  * Menu Update
  * [Purchase Cancel Approval](https://github.com/dcblock/wiki/wiki/Restful-API-%EC%A0%95%EC%9D%98#%EA%B5%AC%EB%A7%A4-%EC%B7%A8%EC%86%8C-%EC%8A%B9%EC%9D%B8%EB%B0%B1%EC%98%A4%ED%94%BC%EC%8A%A4%EC%97%90%EC%84%9C%EB%A7%8C-%EA%B0%80%EB%8A%A5) ![](https://img.shields.io/badge/status-up-brightgreen.svg)
* Admin API
  * 관리자 등록
  * 관리자 정보 관리
  * 사용자 등록
  * 사용자 정보 관리
  * [사용자 정보 조회](https://github.com/dcblock/wiki/wiki/Restful-API-%EC%A0%95%EC%9D%98#%EC%82%AC%EC%9A%A9%EC%9E%90-%EC%A0%95%EB%B3%B4-%EC%A1%B0%ED%9A%8C) 

***
### 메뉴 목록 조회
카페에서 제공하는 모든 메뉴의 목록을 조회한다.
```
GET /menus
```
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

***
### 영수증 번호 요청
구매를 위한 영수증 번호를 요청한다. 
```
POST /purchases/purchase/receipt/id
```
#### Request Body
```json
{
  "rfid": "1234567890" // Hash()는 적용예정
}
```
#### Response Body
```json
{
  "receipt_id": "0001",
  "name": "홍길동",
  "date": "2018-11-12T14:30:20+0900"
}
```

***
### 구매 요청
 구매를 요청한다.
```
POST /purchases/purchase/receipt/{receipt_id}
```
#### Request Body
```json
{
  "purchases": [
    {
      "category": 100,
      "code": 1,
      "price": 1000,
      "opt_type": 0,
      "opt_size": 0,
      "count": 5
    },
    {
      "category": 200,
      "code": 8,
      "price": 1500,
      "opt_type": 1,
      "opt_size": 0,
      "count": 1
    }
  ]
}
```
#### Response Body
```json
{
  "total_price": 25000,
  "total_dc_price": 15000,
  "purchased_date": "2018-11-12T13:12:12+0900"
}
```

***
### 구매 취소 요청
요청한 구매에 대해 취소를 요청한다.
```
PATCH /purchases/purchase/receipt/{receipt_id}/cancel
```
#### Parameter
Name       |Type   |Description
-----------|-------|-----------------------------------
receipt_id |string | **필수**. 영수증 id
#### Response Body
```json
{
  "purchase_cancels": [
    {
      "category": 100,
      "code": 1,
      "price": 1000,
      "opt_type": 0,
      "opt_size": 0,
      "count": 5
    },
    {
      "category": 200,
      "code": 8,
      "price": 1500,
      "opt_type": 1,
      "opt_size": 0,
      "count": 1
    }
  ]
}
```

***
### 사용자 이용 내역 조회
사용자의 구매 목록을 요청한다.
```
GET /purchases/users?rfid=1234567890&q="검색조건이들어갈예정"
```
 
***
### 구매 취소 승인(백오피스에서만 가능)
사용자가 구매 취소를 요청에 대해 승인한다. 
```
PATCH /purchases/purchase/receipt/{receipt_id}/cancel-approval
```
#### Parameter
Name       |Type   |Description
-----------|-------|-----------------------------------
receipt_id |string | **필수**. 영수증 id
#### Response Body
```json
{
  "purchase_canceleds": [
    {
      "category": 100,
      "code": 1,
      "price": 1000,
      "opt_type": 0,
      "opt_size": 0,
      "count": 5
    },
    {
      "category": 200,
      "code": 8,
      "price": 1500,
      "opt_type": 1,
      "opt_size": 0,
      "count": 1
    }
  ]
}
```

***
### 구매 취소 요청한 목록 조회
필요하지 하지 않을까?

***
### 사용자 정보 조회
사용자의 정보를 조회한다.
```
GET /users
```
#### Parameter
필수 파라미터 중에 한개만 사용.

**Name**|**Type**|**Description**
--------|--------|---------------
`rfid`  | string | **필수**. 검색하려는 사용자의 rfid
`email` | string | **필수**. 검색하려는 사용자의 email

#### Example
rfid가 `1234567890` 사용자를 조회하는 URL은 다음과 같다.
```
http://IP:PORT/api/caffe/users?rfid=Hash(1234567890)
```
email이 `hong@digicap.com` 사용자를 조회하는 URL은 다음과 같다.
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
  "leave": false
}
```

### 카테고리 목록 조회
카페에서 제공하는 카테고리 목록을 조회한다.
```
GET /categories
```
#### Response Example
```json
[
    {
        "name": "Coffee",
        "order": 0,
        "code": 100
    },
    {
        "name": "Tea",
        "order": 1,
        "code": 200
    },
    {
        "name": "Drink",
        "order": 2,
        "code": 300
    }
]
```

### 구매목록 URI 생성 요청
카페에서 제공하는 카테고리 목록을 조회한다.
```
POST /purchases/tokens/purchased
```
#### Request Body
```json
{
  "rfid": "1234567890" // Hash()는 적용예정
}
```

#### Response Body
```json
{
  "uri": "http://10.1.103.12:8080/api/caffe/purchases/purchased/users/1234567890123456789123456789"
}
```

### 메뉴 삭제   
카페에서 제공하는 메뉴를 삭제한다.
```
DELETE /menus
```
#### Request Body
```json
[
  {
    "category": 12,
    "code": 11
  },
  {
    "category": 700,
    "code": 4
  }
]
```

#### Response Body
```json
// 성공 경우
[]
```

```json
// 삭제 실패 항목만 전달
[
  {
    "category": 12,
    "code": 11
  }
]
```
***
### Admin API 작성중
### 관리자 등록
```
POST /api/admin
{
  "id" : "admin",
  "password" : "aaaaaaaa",
  "name" : "Admin",
  "email" : "admin@digicaps.com",
  "company" : "DigiCAP",
  "permission" : 1
}
```
### 관리자 정보관리
```
GET /api/admin
{
 "Admin" : [
    {
      "index" : 1
      "id" : "admin",
      "password" : "aaaaaaaa",
      "name" : "Admin",
      "email" : "admin@digicaps.com",
      "company" : "DigiCAP",
      "permission" : 1
    }, 
    {
      "index" : 2
      "id" : "manager",
      "password" : "bbbbbbbb",
      "name" : "Manager",
      "email" : "admin@digicaps.com",
      "company" : "DigiCAP",
      "permission" : 2
    }, 
  ]
}
```
### 관리자 정보 수정
```
> 해당 인덱스의 관리자 정보 전체 수정
PUT /api/admin/{index}
{
  "index" : 1
  "id" : "admin",
  "password" : "cccccccc",
  "name" : "Han",
  "email" : "boss@digicaps.com",
  "company" : "DigiCAP",
  "permission" : 1
}
```

```
### 사용자 등록
 > 관리자 등록과 같은 방법으로 처리 예정
```

```
### Admin API List
* 관리자 로그인 : POST /api/login
 > RequestBody : id, password
* 관리자 정보 획득 : GET /api/admin/{id}
* 관리자 정보 리스트 : GET /api/admin
* 관리자 정보 등록 : POST /api/admin
* 관리자 정보 수정 : PATCH /api/admin/{id}
* 관리자 정보 삭제 : DELETE /api/admin/{id}

* 회원 정보 획득 : GET /api/users
 > Parameter : rfid, email
* 회원 정보 리스트 : GET /api/users/{paging}
* 회원 정보 등록 : POST /api/users
* 회원 정보 수정 : PATCH /api/users/{index}
* 회원 정보 삭제 : DELETE /api/users/{index}
```