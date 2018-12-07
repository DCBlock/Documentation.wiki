## Manager Page 기능 목록
* 사용자 등록/수정/삭제 (manageuser)
* 메뉴 관리 (managemenu)
* 통계 (viewstatistics)
* 관리자 (manageadmin)

## JWT 토큰 정의
~~~
_Header_
{
  "typ": "JWT",
  "alg": "HS256"
}

※ HS256(HMAC with SHA256)서명의 Test용 Secret Key는 임의로 사용하고, 
config 외부 설정 가능하게 하여 배포시 정한 값을 사용하기로 한다.

_Payload_
{
        // 토큰 발행자
	"iss":"dcadmin",   
        // 토큰 만료 일자
	"exp":1518239022,   
        // 토큰 발행 일자 
	"iat": 1516239022,
        // 각 API에서 누가 먼짓을 했는지 책임추적을 위해 로깅을 할 경우 필요로 예상
	"id":"cheery",    
        // 해당 사용자의 역할  
	"scope":"operator",
        // 해당 사용자의 허용되는 권한
	"authorities":[ROLE_MANAGEUSER, ROLE_MANAGEMENT, ROLE_VIEWSTATISTICS, ROLE_MANAGEADMIN], 
        // 해당 사용자의 소속
	"company":"digicap"  
}
~~~

## Registered Claims
* exp: UNIX timestamp when the token expires (Expiration)
* iat: UNIX timestamp when the token was created (Issued At)

## Private Claims
### id
* user id
### ~~roles~~ scope

※  인증(authentication)된 사용자의 데이터 접근 범위 제한

* ~~"admin"~~ "ADMIN" (all access) / 내부코드 : 1000
* ~~"operator"~~ "OPERATOR" (partial access) / 내부코드 : 2000
* ~~"user"~~ "USER" (only read access) / 내부코드 : 3000

### ~~grants~~ authorities

※  인증(authentication)된 사용자의 인가(authorization) 수준

* ~~"manageuser"~~ "ROLE_MANAGEUSER"
* ~~"managemenu"~~ "ROLE_MANAGEMENT"
* ~~"viewstatistics"~~ "ROLE_VIEWSTATISTICS"
* ~~"manageadmin"~~ "ROLE_MANAGEADMIN"

### company

※  데이터 조회 변경시 company 타입에 연관된 데이터만 처리해야 한다. (2층에 또 다른 업체 입주 가능성 높음)

* "digicap"

(예) digicap 타입은 조회시 where 조건 없이 전체 조회

* "covison" 

(예) covision 타입은 조회시 where 조건으로 필터링 조회

---------------------------------

※ 주의 사항

모든 요청에 대한 처리는 company type으로 필터링된 데이터만 CRUD 되어야 한다. 

단, "digicap"을 제외한 회사에 대하여 적용되어야 한다.



## 권한 메트릭스 예시

멀티 테넌트_(Multi-tenant) 환경이 아닌 디지캡만 사용했을 경우에는 roles만으로 역활 구분이 단순했을 것이다.
다중 사용자 그룹(covision 등등)이 고려되는 Multi-tenant 구조가 필요하게 됨으로써 특정 조직의 사용자 그룹에 대한 데이터 엑세스 권한을 제어해야 한다.
실제 대부분의 클라우드 SASS 서비스가 Multi-tenant 아키텍트이다.

### api/caffe/menus/* - roles matrix
|roles|route|verb|allowed|
|--|--|--|--|
|admin|/menus/* |GET|true|
|admin|/menus/* |PATCH|true|
|admin|/menus/* |POST|true|
|admin|/menus/* |DELETE|true|
||||
|[company==digicaps]||||
|operator|/menus/*|GET|true|
|operator|/menus/*|PATCH|true|
|operator|/menus/*|POST|true|
|operator|/menus/*|DELETE|true|
|[company==other]||||
|operator|/menus/*|GET|false|
|operator|/menus/*|PATCH|false|
|operator|/menus/*|POST|false|
|operator|/menus/*|DELETE|false|

### api/caffe/menus/* - grant matrix
|grant|route|verb|allowed|
|--|--|--|--|
|managemenu|/menus/* |GET|true|
|managemenu|/menus/* |PATCH|true|
|managemenu|/menus/* |POST|true|
|managemenu|/menus/* |DELETE|true|
||||
|others|/menus/* |GET|false|
|others|/menus/* |PATCH|false|
|others|/menus/* |POST|false|
|others|/menus/* |DELETE|false|
