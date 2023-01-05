# Product(상품)

## DB 스키마
|순서|PK|AI|FK|Nullable|Logical Name|Name|Type|Default|Description|
|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--|:--|
|1|O|O|X|X|상품ID|id|BIGINT|||
|2|X|X|X|X|상품명|name|VARCHAR(255)|||
|3|X|X|X|X|상품설명|description|VARCHAR(255)|||
|4|X|X|O|X|사용자ID|userId|VARCHAR(255)|||
|5|X|X|X|X|생성일시|createdDate|TIMESTAMP|CURRENT_TIMESTAMP|데이터 생성일시|
|6|X|X|X|X|변경일시|modifiedDate|TIMESTAMP|CURRENT_TIMESTAMP|데이터 최종변경일시|

## 상품 저장
- 사용자가 리스트에 담은 상품정보를 저장한다.
- 사용자의 로그인 토큰 필요합니다.
### 입력
- 필수입력
    - token
    - List<Product>
        - name
        - description
- 자동입력
    - id
    - createdDate
    - modifiedDate
### URL
POST http://localhost:8080/products/registration
### 결과
- 정상가입 : 201(CREATED)
- 실패 : 
    - 발급 토큰 정보 불일치 : 401(UNAUTHORIZED)

## 상품 삭제
사용자의 상품 리스트에서 선택한 상품을 삭제한다. 
### 입력
- 필수입력
    - token
    - List<Product>
        - id
### 출력
- 정상 : 200(OK)
- 실패 : 
    - 발급 토큰 정보 불일치 : 401(UNAUTHORIZED)
    - 상품 정보 불일치 : 400(BAD REQUEST)

## 상품 조회
- 사용자들의 리스트에 담겼던 전체 상품들의 정보를 조회한다.
- 페이징 처리 통해 
### 입력
- 조회하고자 하는 상품의 정보(name, description) optional 입력
### 출력
- 정상 : 200(OK)


## 상품 리스트 공유
- 사용자 본인이 선택한 상품의 정보 리스트를 선택한 발송구분에 맞는 형태로 만들어준다.(혹은 전달받기를 원하는 사용자 정보를 입력받아 선택한 상품정보를 해당 수신자 리스트에 추가한다.) 
### 입력
### 출력
