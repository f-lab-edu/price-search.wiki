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
|7|x|x|x|x|생년월일|birthDate|CHAR(8)|||
|8|x|x|x|x|성별|gender|VARCHAR(6)|||
|9|x|x|x|x|전화번호|tel|VARCHAR(255)|||
|10|x|x|x|x|이메일|email|VARCHAR(255)|||
|11|x|x|x|o|주소|address|VARCHAR(255)|||
|12|x|x|x|x|가입일|registrationDate|TIMESTAMP|||
|13|x|x|x|x|약관동의여부|termsAgreeYn|CHAR(1)|||
|14|x|x|x|x|약관동의일시|termsAgreeDate|TIMESTAMP|||
|15|x|x|x|o|휴면일시|dormantDate|TIMESTAMP|||
|16|x|x|x|o|탈퇴일시|withdrawalDate|TIMESTAMP|||
|17|x|x|x|x|유저상태|userStatus|VARCHAR(255)|||
|18|x|x|x|x|최종수정일|lastUpdateDate|TIMESTAMP|||

## 회원가입
- Price Search 애플리케이션의 신규 회원가입 기능입니다.
- 카카오, 네이버 연동 회원가입 / 이메일 인증 회원가입을 지원합니다.
- [사용자ID], [플랫폼타입 + 이메일] 기준 중복가입불가합니다.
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
    - 중복 : 409(CONFLICT)
    - 입력값 검증 오류 : 400(BAD REQUEST)

## 로그인
- 애플리케이션 로그인 기능입니다. 
- (비밀번호 암호화 전략 조사 후 적용 필요)
### 입력
- 필수 입력
    - userId
    - password
### URL
POST http://localhost:8080/users/signIn
### 출력
- 성공 : 200(OK)
- 실패 : 
    - 401(UNAUTHORIZED)
    - 307(TEMPORARY_REDIRECT) ../error

## 회원정보조회
- 로그인한 사용자 본인의 정보를 조회하는 기능입니다.
- 로그인 토큰이 발급된 이후 ~ 만료이전까지만 가능합니다.
### 입력
- 필수입력 : 
    - token
### URL
GET http://localhost:8080/users/info
### 출력
- 성공 : 200(OK)
- 실패 : 
    - 토큰 회원정보 불일치 : 401(UNAUTHORIZED)

## 회원정보수정 - 비밀번호 제외
- 로그인한 사용자 본인의 정보를 수정하는 기능입니다.
- 로그인 토큰이 발급된 이후 ~ 만료이전까지만 가능합니다.
### 입력
- 필수입력 : 
    - token
### URL
PATCH http://localhost:8080/users/info
### 출력
- 성공 : 200(OK)
- 실패 : 
    - 토큰 회원정보 불일치 : 401(UNAUTHORIZED)

## 회원정보수정 - 비밀번호
- 로그인한 사용자 본인의 비밀번호를 수정하는 기능입니다.
- 로그인 토큰이 발급된 이후 ~ 만료이전까지만 가능합니다.
### 입력
- 필수입력 : 
    - token
    - passwordOld
    - passwordNew
### URL
PATCH http://localhost:8080/users/password
### 출력
- 성공 : 200(OK)
- 실패 :
    - 토큰 회원정보 불일치 : 401(UNAUTHORIZED)
    - 변경전비밀번호 불일치 : 400(BAD REQUEST)

## 로그아웃
- 사용자 로그아웃 기능입니다.
- 발급토큰을 만료처리합니다.
- 로그인 토큰이 발급된 이후 ~ 만료이전까지만 가능합니다.
### 입력
- 필수입력 : 
    - token
### URL
PATCH http://localhost:8080/users/signOut
### 출력
- 성공 : 200(OK)
- 실패 : 
    - 토큰 회원정보 불일치 : 401(UNAUTHORIZED)

## 회원탈퇴
- 로그인한 사용자 회원탈퇴 기능입니다.
- 로그인 토큰이 발급된 이후 ~ 만료이전까지만 가능합니다.
### 입력
- 필수입력 : 
    - token
### URL
PATCH http://localhost:8080/users/withdrawal
### 출력
- 성공 : 200(OK)
- 실패 : 
    - 토큰 회원정보 불일치 : 401(UNAUTHORIZED)