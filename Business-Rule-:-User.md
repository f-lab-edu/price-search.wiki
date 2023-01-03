# User(사용자)

## DB 스키마
TBD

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
TBD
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