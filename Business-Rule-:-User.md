# User(사용자)

## DB 스키마
|순서|PK|AI|FK|Nullable|Logical Name|Name|Type|Default|Description|
|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--|:--|
|1|o|x|x|x|사용자ID|userId|VARCHAR(255)|||
|2|x|x|x|x|비밀번호|password|VARCHAR(255)|||
|3|x|x|x|x|플랫폼 타입|platformType|VARCHAR(255)|||
|4|x|x|x|x|토큰|token|VARCHAR(255)|||
|5|x|x|x|x|역할 타입|roleType|VARCHAR(255)|||
|6|x|x|x|x|사용자이름|userName|VARCHAR(255)|||
|7|x|x|x|x|생년월일|birthDate|VARCHAR(255)|||
|8|x|x|x|x|성별|gender|VARCHAR(255)|||
|9|x|x|x|x|전화번호|tel|VARCHAR(255)|||
|10|x|x|x|x|이메일|email|VARCHAR(255)|||
|11|x|x|x|x|주소|address|VARCHAR(255)|||
|12|x|x|x|x|가입일|registrationDate|VARCHAR(255)|||
|13|x|x|x|x|약관동의여부|termsAgreeYn|VARCHAR(255)|||
|14|x|x|x|x|약관동의일시|termsAgreeDate|VARCHAR(255)|||
|15|x|x|x|x|휴면일시|dormantDate|VARCHAR(255)|||
|16|x|x|x|x|탈퇴일시|withdrawalDate|VARCHAR(255)|||
|17|x|x|x|x|유저상태|userStatus|VARCHAR(255)|||
|18|x|x|x|x|수정일|lastUpdateDate|VARCHAR(255)|||

## 회원가입
Price Search 애플리케이션의 신규 회원가입 기능입니다.
카카오, 네이버 연동 회원가입 / 이메일 인증 회원가입을 지원합니다.
### 입력
- 필수입력
    - userId(사용자ID)
    - password(비밀번호)
    - userName(사용자이름)
    - birthDate(생년월일)
    - gender(성별)
    - tel(전화번호)
    - email(이메일)
    - address(주소)
    - termsAgreeYn(약관동의여부)
    - platformType(플랫폼타입)

- 자동입력
    - userStatus(유저상태)
    - registrationDate(가입일자)
    - termsAgreeYn(약관동의일자)
    - roleType(역할타입)
### URL
POST http://localhost:8080/users/signUp
### 결과
- 정상가입 : 201(CREATED)
- 실패 : 
    - 아이디 중복 : 409(CONFLICT)
    - 입력값 검증 오류 : 400(BAD REQUEST)
## 로그인
애플리케이션 로그인 기능입니다. 사용자별 
### 입력
### 출력
## 로그아웃
TBD
### 입력
### 출력
## 회원탈퇴
TBD
### 입력
### 출력