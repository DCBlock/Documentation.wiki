## DB 접속 정보
* 카카오톡으로 별도로 공유

## DB 테이블
* Users Table
* Menus Table
* Purchases Table

### Users Table
* name
  * text type
* email(key)
  * text type
* company
  * text type
* rfid(key)
  * uuid type
* reg_date
  * timestamp(with timezone)
  * default: currenttime
* update_date
  * timestamp(with timezone)
  * default: currenttime

### Menus Table
* id(key)
  * uuid type
  * ex) af9a3975-061d-4275-84ea-cd287f9d4832
* category
  * text type
* name(key, 영문, 소문자, 빈칸X, 공백X, 언더바O, 슬래시x)
  * text type
  * ex) americano
  * ex) ice_americano
* name_kor
  * text type
  * ex) 아메리카노
* price
  * integer type
  * ex) 3000
* dc_digicap
  * integer type
  * ex) 25
* dc_covision
  * integer type
  * ex( 15
* image_path
  * text type
* reg_date
  * timestamp(with timezone)
  * default: currenttime
* update_date
  * timestamp(with timezone)
  * default: currenttime

### Purchases Table
* index(key, db_sequence를 사용)
  * integer type
* rfid(users table의 rfid)
  * uuid type
* id(menus talble의 id)
  * uuid type
* date
  * timestamp(with timezone)
  * default: currenttime
* count
  * integer type
* prise
  * integer type
* dc_prise
  * long type
* ~~reg_date~~