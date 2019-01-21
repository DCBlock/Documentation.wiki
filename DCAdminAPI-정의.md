## API Version
* [참고 자료](https://restfulapi.net/versioning/)
* API Version은 Request Header에 Accept에 다음과 같이 설정한다.
```
Accept: application/vnd.digicap.v1+json
```

## API URL 구조
* Admin Server API URL 구조는 IP:PORT/api/admin/{상세URL} 이다.
```
http://IP:PORT/api/admin/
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
## JWT 인증 토큰 정의
- [JWT 인증 토큰 정의](https://github.com/dcblock/wiki/wiki/JWT-인증-토큰-정의)

## Account Sample
|ID|Password|SCOPE|
|--|--------|-----|
|admin|admin1234|ADMIN|
|cherry|cherry|OPERATOR|
|covision|covision|OPERATOR|
|testuser|testuser|USER|

## API 목록

* Admin API
  * [관리자 로그인](https://github.com/dcblock/wiki/wiki/DCAdminAPI-%EC%A0%95%EC%9D%98#%EA%B4%80%EB%A6%AC%EC%9E%90-%EB%A1%9C%EA%B7%B8%EC%9D%B8)  ![](https://img.shields.io/badge/status-up-brightgreen.svg)
  * [토큰 검증](https://github.com/dcblock/wiki/wiki/DCAdminAPI-%EC%A0%95%EC%9D%98#%ED%86%A0%ED%81%B0-%EA%B2%80%EC%A6%9D)  ![](https://img.shields.io/badge/status-up-brightgreen.svg)
  * [관리자 등록](https://github.com/dcblock/wiki/wiki/DCAdminAPI-%EC%A0%95%EC%9D%98#%EA%B4%80%EB%A6%AC%EC%9E%90-%EB%93%B1%EB%A1%9D) ![](https://img.shields.io/badge/status-up-brightgreen.svg)
  * [관리자 정보](https://github.com/dcblock/wiki/wiki/DCAdminAPI-%EC%A0%95%EC%9D%98#%EA%B4%80%EB%A6%AC%EC%9E%90-%EC%A0%95%EB%B3%B4) ![](https://img.shields.io/badge/status-up-brightgreen.svg)
  * [관리자 목록](https://github.com/dcblock/wiki/wiki/DCAdminAPI-%EC%A0%95%EC%9D%98#%EA%B4%80%EB%A6%AC%EC%9E%90-%EB%AA%A9%EB%A1%9D) ![](https://img.shields.io/badge/status-up-brightgreen.svg)
  * [관리자 정보 수정](https://github.com/dcblock/wiki/wiki/DCAdminAPI-%EC%A0%95%EC%9D%98#%EA%B4%80%EB%A6%AC%EC%9E%90-%EC%A0%95%EB%B3%B4-%EC%88%98%EC%A0%95) ![](https://img.shields.io/badge/status-up-brightgreen.svg)
  * [관리자 정보 삭제](https://github.com/dcblock/wiki/wiki/DCAdminAPI-%EC%A0%95%EC%9D%98#%EA%B4%80%EB%A6%AC%EC%9E%90-%EC%A0%95%EB%B3%B4-%EC%82%AD%EC%A0%9C) ![](https://img.shields.io/badge/status-up-brightgreen.svg)
  * [회원정보 등록](https://github.com/dcblock/wiki/wiki/DCAdminAPI-%EC%A0%95%EC%9D%98#%ED%9A%8C%EC%9B%90%EC%A0%95%EB%B3%B4-%EB%93%B1%EB%A1%9D) ![](https://img.shields.io/badge/status-up-brightgreen.svg)
  * [회원정보](https://github.com/dcblock/wiki/wiki/DCAdminAPI-%EC%A0%95%EC%9D%98#%ED%9A%8C%EC%9B%90%EC%A0%95%EB%B3%B4)  ![](https://img.shields.io/badge/status-up-brightgreen.svg)
  * [회원정보 목록](https://github.com/dcblock/wiki/wiki/DCAdminAPI-%EC%A0%95%EC%9D%98#%ED%9A%8C%EC%9B%90%EC%A0%95%EB%B3%B4-%EB%AA%A9%EB%A1%9D)  ![](https://img.shields.io/badge/status-up-brightgreen.svg)
  * [회원정보 수정](https://github.com/dcblock/wiki/wiki/DCAdminAPI-%EC%A0%95%EC%9D%98#%ED%9A%8C%EC%9B%90%EC%A0%95%EB%B3%B4-%EC%88%98%EC%A0%95)  ![](https://img.shields.io/badge/status-up-brightgreen.svg)
  * [회원정보 삭제](https://github.com/dcblock/wiki/wiki/DCAdminAPI-%EC%A0%95%EC%9D%98#%ED%9A%8C%EC%9B%90%EC%A0%95%EB%B3%B4-%EC%82%AD%EC%A0%9C)  ![](https://img.shields.io/badge/status-up-brightgreen.svg)
***
### 관리자 로그인
```
POST /api/login
```
#### Request Body
```json
{
  "id" : "admin",
  "password" : "12345678"
}
```
#### Response Body
```json
HTTP/1.1 200 OK
Content-Type: application/json;charset=UTF-8
{
  "access_token":"eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3...(중략)...6InBpZFJBZ3hhK01RPSJ9.8c2eTL8oCgVUNj3WSD1OMxbnxKWzr36vhaHbB3Ozg2U",
  "token_type":"Bearer",
  "expires_at":1512448740,
}
```

* 토큰 사용하기

요청 결과로 갱신된 새로운 access_token과 Token 인증 방식은 "bearer" 인증 방식을 사용한다.
bearer authentication 방식은 요청 헤더에 "Authorization: Bearer < token >" 형태로 전송되어야 한다.
이 방식은 OAuth를 위해서 고안된 방법이며 RFC 6750에 표준 명세되어 있다.

* 토큰 재발행과 재사용 방법 (refresh_token)

access_token의 유효기간 만료 직전 access_token 기간 갱신 방법

### 토큰 검증
 > 현재 만료시간은 60초로 설정되어 있음
```
POST /api/validation
```
#### Request Header
Name       |Type   |Description
-----------|-------|-----------------------------------
Authorization |string | JWT Header(Bearer eyjb...(Token))

#### Response Body
```json
HTTP/1.1 200 OK
Content-Type: application/json;charset=UTF-8
{
  "code": 200,
  "reason": "success"
}
```

### 관리자 등록
```
POST /api/admin
```
#### Request Body
```json
HTTP/1.1 200 OK
Content-Type: application/json;charset=UTF-8
{
  "id" : "manager2",
  "password" : "abcd1234",
  "name" : "Jung",
  "email" : "manager2@digicaps.com",
  "company" : "DigiCAP",
  "scope" : "OPERATOR"
}
```
#### Response Body
```json
{
  "code": 200,
  "reason": "success"
}
```
### 관리자 정보
```
GET /api/admin/{id}
```
#### Parameter
Name       |Type   |Description
-----------|-------|-----------------------------------
id |string | Admin ID

#### Response Body
```json
HTTP/1.1 200 OK
Content-Type: application/json;charset=UTF-8
{
  "index": 1,
  "id": "admin",
  "password": "12345678",
  "name": "Admin",
  "email": "admin@digicaps.com",
  "company": "DigiCAP",
  "scope": "ADMIN",
  "regdate": 1542710060340,
  "updatedate": 1542710060340
}
```
### 관리자 목록
```
GET /api/admin/page/{paging}
```
#### Parameter
Name       |Type   |Description
-----------|-------|-----------------------------------
paging |integer | 페이징 처리(10개씩 묶음 1,2,3 ...)

#### Response Body
```json
HTTP/1.1 200 OK
Content-Type: application/json;charset=UTF-8
{
    "total_pages" : 2,
    "lists": [
        {
            "index": 1,
            "id": "admin",
            "password": "abcd1234",
            "name": "Admin",
            "email": "admin@digicaps.com",
            "company": "DigiCAP",
            "scope": "ADMIN",
            "regdate": 1542710060340,
            "updatedate": 1542710060340
        },
        {
            "index": 2,
            "id": "manager",
            "password": "bbbbbbbb",
            "name": "Kim",
            "email": "manager@digicaps.com",
            "company": "DigiCAP",
            "scope": "OPERATOR",
            "regdate": 1542781565825,
            "updatedate": 1542782304799
        }
    ]
}
```
### 관리자 정보 수정
```
PATCH /api/admin/{id}
```
#### Request Body
```json
HTTP/1.1 200 OK
Content-Type: application/json;charset=UTF-8
{
  "id" : "manager",
  "password" : "bbbbbbbb",
  "name" : "Kim",
  "email" : "manager@digicaps.com",
  "company" : "DigiCAP",
  "scope" : "OPERATOR"
}
```

#### Response Body
```json
HTTP/1.1 200 OK
Content-Type: application/json;charset=UTF-8
{
  "code": 200,
  "reason": "success"
}
```
### 관리자 정보 삭제
```
DELETE /api/admin/{id}
```
#### Parameter
Name       |Type   |Description
-----------|-------|-----------------------------------
id |string | AdminID

#### Response Body
```json
HTTP/1.1 200 OK
Content-Type: application/json;charset=UTF-8
{
  "code": 200,
  "reason": "success"
}
```

### 회원정보 등록

**RFCard ID값 변환 규칙**

등록 과정에서 sha256된 id 값을 전송하여 backend에 저장/관리 하도록 한다.
이후에 backend에서 rfid 관련 입/출력은 sha256(rfid)를 해쉬코드를 사용하도록 한다.

> ID (Decimal):
> 3399775588
>
> rfid with SHA256 (String): 
> 665912DA70E7989D466A98AAE10DE30260DD51AB380643026DF25646EB94264B

```
POST /api/users
```
#### Request Body
```json
HTTP/1.1 200 OK
Content-Type: application/json;charset=UTF-8
{
  "email" : "test@digicaps.com",
  "rfid" : "aabbcc0023",
  "name" : "kim",
  "company" : "DigiCAP",
  "leave" : false
}
```
#### Response Body
```json
HTTP/1.1 200 OK
Content-Type: application/json;charset=UTF-8
{
  "code": 200,
  "reason": "success"
}
```
#### Response Body(Error Case)
```json
### 회원정보
```json
HTTP/1.1 200 OK
Content-Type: application/json;charset=UTF-8
{
  "code": -100,
  "reason": "EMAIL OR RFID VALUE IS NULL"
}
```
```json
HTTP/1.1 200 OK
Content-Type: application/json;charset=UTF-8
{
  "code": -200,
  "reason": "EMAIL OR RFID VALUE IS EXIST"
}
```
GET /api/users?rfid={rfid} or email={email}
```
#### Parameter
Name       |Type   |Description
-----------|-------|-----------------------------------
rfid |string | RFID or E-mail 

#### Response Body
```json
HTTP/1.1 200 OK
Content-Type: application/json;charset=UTF-8
{
  "index": 0,
  "email": "hong@digicaps.com",
  "rfid": "1234567890",
  "name": "홍길동",
  "company": "digicap",
  "leave": false,
  "regdate": 1542083153369,
  "updatedate": 1542083153369
}
```
### 회원정보 목록
```
GET /api/users/page/{paging}
```
#### Parameter
Name       |Type   |Description
-----------|-------|-----------------------------------
paging |integer | 페이징 처리(10개씩 묶음 1,2,3 ...)

#### Response Body
```json
HTTP/1.1 200 OK
Content-Type: application/json;charset=UTF-8
{
    "total_pages" : 2,
    "lists": [
        {
            "index": 0,
            "email": "hong@digicaps.com",
            "rfid": "1234567890",
            "name": "홍길동",
            "company": "digicap",
            "leave": false,
            "regdate": 1542083153369,
            "updatedate": 1542083153369
        },
        ... 중략 ...
        {
            "index": 10,
            "email": "test8@digicaps.com",
            "rfid": "aabbcc0008",
            "name": "kim",
            "company": "DigiCAP",
            "leave": false,
            "regdate": 1542783698711,
            "updatedate": 1542783698711
        },
        {
            "index": 11,
            "email": "test9@digicaps.com",
            "rfid": "aabbcc0009",
            "name": "kim",
            "company": "DigiCAP",
            "leave": false,
            "regdate": 1542783704961,
            "updatedate": 1542783704961
        }
    ]
}
```
### 회원정보 수정
```
PATCH /api/users/{index}
```
#### Parameter
Name       |Type   |Description
-----------|-------|-----------------------------------
index |string | Index

#### Request Body
```json
{
  "index" : 4,
  "email" : "test004@digicaps.com",
  "rfid" : "aabbcc0023",
  "name" : "kim",
  "company" : "DigiCAP",
  "leave" : false
}
```
#### Response Body
```json
HTTP/1.1 200 OK
Content-Type: application/json;charset=UTF-8
{
  "code": 200,
  "reason": "success"
}
```
### 회원정보 삭제
```
POST /api/users/{index}
```
#### Parameter
Name       |Type   |Description
-----------|-------|-----------------------------------
index |string | Index

#### Response Body
```json
HTTP/1.1 200 OK
Content-Type: application/json;charset=UTF-8
{
  "code": 200,
  "reason": "success"
}
```