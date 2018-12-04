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
	"roles":["operator"],
        // 해당 사용자의 허용되는 권한
	"grants":[manageuser, managemenu, viewstatiscs, manageadmin], 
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
### roles

※  계정의 타입 정도의 의미로 사용

* "admin" (all access)
* "operator" (partial access)
* "user" (only read access)

### grants

※  접근 권한의 종류

* "manageuser"
* "managemenu"
* "viewstatistics"
* "manageadmin"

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
