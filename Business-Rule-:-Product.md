# Product(상품)

## DB 스키마
|순서|PK|AI|FK|Nullable|Logical Name|Name|Type|Default|Description|
|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--|:--|
|1|o|x|x|x||id|VARCHAR(255)|||
|2|x|x|x|x||password|VARCHAR(255)|||
|3|x|x|x|x||platformType|VARCHAR(255)|||
|4|x|x|x|x||token|VARCHAR(255)|||

## 상품 저장
사용자가 리스트에 담은 상품정보를 저장한다.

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

## 상품 삭제
사용자의 상품 리스트에서 선택한 상품을 삭제한다. 
### 입력
### 출력

## 상품 리스트 공유

### 입력
### 출력

## 상품 조회 -> Price 로 옮김
사용자들의 리스트에 담겼던 상품들의 정보를 조회한다.
### 입력
### 출력