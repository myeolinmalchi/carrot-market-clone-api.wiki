### `api/v1/users`

#### POST

-   사용자 정보를 등록한다.

##### Request Header:

```json
{
    "Content-Type": "multipart/form-data"
}
```

##### Request Body:

###### 이미지 파트

-   form name: "file"
-   사용자가 록한 프로필 이미지를 포함한다.

###### json 파트

-   form name: "json"
-   프로필 이미지를 제외한 사용자의 정보를 json string으로 포함한다.

```json
{
    "email": "[example@gmail.com, 중복 불가](string)",
    "pw": "[8자 이상, 대소문자, 숫자 및 특수문자 하나 이상 포함](string)",
    "nickname": "[10자 이하, 중복 불가](string)"
}
```

##### Response:

###### 201 Created:

-   사용자가 성공적으로 등록됨.

###### 422 Unprocessable Entity:

-   사용자 정보가 유효성 검사를 통과하지 못함.
-   body:

```json
{
    "email": "이메일 유효성 검사 결과(optional, string)",
    "pw": "비밀번호 유효성 검사 결과(optional, string)",
    "nickname": "별칭 유효성 검사 결과(optional, string)"
}
```

-   유효성 검사에서 통과한 항목은 값이 비어있음.
-   프로필 사진은 유효성 검사를 시행하지 않음.

###### 400 Bad Request

-   올바르지 않은 요청.
-   body:

```json
{
    "message": "오류 메세지(string)"
}
```

### `api/v1/users/{user_id}`

#### GET

-   사용자 정보를 불러온다.

##### Reqeust Header:

```json
{
    "Content-Type": "application/json",
    "Authorization": "Access Token(string)"
}
```

##### Response:

###### 200 Ok:

-   사용자 정보를 정상적으로 불러옴.
-   body:

```json
{
    "id": "사용자 아이디(string)",
    "email": "사용자 이메일(string)",
    "nickname": "사용자 별칭(string)",
    "profileImage": "사용자 프로필 사진 url(string)"
}
```

-   비밀번호는 암호화 되어있기 때문에 불러오지 않는다.

###### 401 Unauthorized:

-   유효하지 않거나 만료된 토큰임.

###### 403 Forbidden:

-   유효한 토큰이나, 사용자 아이디 정보가 일치하지 않음.

###### 404 Not Found:

-   존재하지 않는 사용자임.

#### PUT

-   사용자 정보를 수정한다.

##### Reqeust Header:

```json
{
    "Content-Type": "application/json",
    "Authorization": "Access Token(string)"
}
```

##### Request Body:

```json
{
    "pw": "사용자 비밀번호(string)",
    "nickname": "사용자 별칭(string)",
    "profileImage": "사용자 프로필 사진 url(string)"
}
```

-   id 및 email은 수정할 수 없다.

##### Response:

###### 200 Ok:

-   사용자 정보가 정상적으로 수정됨.

###### 400 Bad Request

-   올바르지 않은 요청.
-   body:

```json
{
    "message": "오류 메세지(string)"
}
```

###### 401 Unauthorized:

-   유효하지 않거나 만료된 토큰임.

###### 403 Forbidden:

-   유효한 토큰이나, 사용자 아이디 정보가 일치하지 않음.

###### 404 Not Found:

-   존재하지 않는 사용자임.

###### 422 Unprocessable Entity:

-   사용자 정보가 유효성 검사를 통과하지 못함.
-   body:

```json
{
    "pw": "비밀번호 유효성 검사 결과(optional, string)",
    "nickname": "별칭 유효성 검사 결과(optional, string)"
}
```

-   유효성 검사를 통과한 항목은 값이 비어있음.
-   프로필 사진은 유효성 검사를 하지 않음.

#### DELETE

-   사용자 정보를 삭제한다.

##### Reqeust Header:

```json
{
    "Content-Type": "application/json",
    "Authorization": "Access Token(string)"
}
```

##### Response:

###### 200 Ok:

-   사용자 정보가 정상적으로 삭제됨.

###### 401 Unauthorized:

-   유효하지 않거나 만료된 토큰임.

###### 403 Forbidden:

-   유효한 토큰이나, 사용자 아이디 정보가 일치하지 않음.

###### 404 Not Found:

-   존재하지 않는 사용자임.

### `api/v1/users/auth/login`

#### POST

-   로그인.

##### Request Header:

```json
{
    "Content-Type": "application/json"
}
```

##### Request Body:

```json
{
    "email": "사용자 아이디(string)",
    "pw": "사용자 비밀번호(string),"
}
```

##### Response:

###### 200 Ok:

-   로그인 성공
-   header:

```json
{
    "Authorization": "Access Token(string)"
}
```

###### 400 Bad Request:

-   올바르지 않은 요청.
-   body:

```json
{
    "message": "오류 메세지(string)"
}
```

###### 401 Unauthorized:

-   사용자의 비밀번호가 일치하지 않음.

###### 404 Not Found:

-   존재하지 않는 사용자임.

### `api/v1/users/{user_id}/products`

#### GET

-   사용자가 등록한 물품 목록을 불러온다.

##### Query String:

-   size: 불러올 물품 수(default: 10, number)
-   last: 이전에 불러온 물품 목록의 마지막 product id. 값이 없을 경우 가장 최근의 물품 목록부터 불러온다.(optional, number)

##### Response:

###### 200 Ok:

-   물품 목록을 정상적으로 불러옴.

```json
{
    "size": "불러온 물품 수(number)",
    "products": [
        {
            "id": "상품 id(number)",
            "title": "상품 제목(string)",
            "price": "상품 가격(optional, number)",
            "regdate": "등록일자(regdate)",
            "views": "조회수(number)",
            "wishes": "담은 수(number)",
            "chatrooms": "채팅방 수 (number)",
            "thumbnail": "게시글 썸네일 이미지 주소(string, optional)"
        }
    ]
}
```

###### 400 Bad Reqeust:

-   올바르지 않은 요청.
-   body:

```json
{
    "message": "오류 메세지(string)"
}
```

###### 404 Not Found:

-   존재하지 않는 사용자임.

#### POST

-   물품을 등록한다.

##### Reqeust Header:

```json
{
    "Content-Type": "multipart/form-data",
    "Authorization": "Access Token(string)"
}
```

##### Request Body:

###### 이미지 파트

-   form name: "files"
-   사용자가 등록한 이미지를 순서대로 포함한다.

###### json 파트

-   form name: "json"
-   이미지를 제외한 물품의 정보를 json string으로 포함한다.

```json
{
    "title": "물품 제목[200자 이하](string)",
    "content": "물품 내용[2000자 이하](string)",
    "price": "물품 가격[0원 이상](optional, number)",
    "categoryId": "카테고리 id[1 ~ 17](number)",
    "userId": "등록할 사용자 id(string)"
}
```

##### Response:

###### 201 Created:

-   물품이 정상적으로 등록됨.

###### 400 Bad Request:

-   올바르지 않은 요청.
-   body:

```json
{
    "message": "오류 메세지(string)"
}
```

###### 401 Unauthorized:

-   유효하지 않거나 만료된 토큰임.

###### 403 Forbidden:

-   물품 정보 및 토큰에 포함된 사용자 id가 일치하지 않음.

###### 422 Unprocessable Entity:

-   물품 정보가 유효성 검사를 통과하지 못함.
-   body:

```json
{
    "title": "물품 제목 유효성 검사 결과(optional, string)",
    "content": "물품 내용 유효성 검사 결과(optional, string)",
    "price": "물품 가격 유효성 검사 결과(optional, string)",
    "categoryId": "카테고리 id 유효성 검사 결과(optional, string)"
}
```

-   유효성 검사를 통과한 항목은 값이 비어있음.
-   카테고리 id, 사용자 id, 이미지 리스트는 유효성 검사를 하지 않음.

### `api/v1/users/{user_id}/products/{product_id}`

#### GET

    - 물품을 담았는지의 여부와 채팅방의 id를 포함하여 단일 물품 정보를 불러온다.

##### Request Header:

```json
{
    "Authorization": "Access Token(string)"
}
```

##### Response:

###### 200 Ok:

-   물품 정보를 불러옴.
-   body:

```json
{
    "id": "물품 id(string)",
    "title": "게시글 제목(string)",
    "content": "게시글 내용(string)",
    "price": "물품 가격(number, optional)",
    "categoryId": "물품의 카테고리 id(number)",
    "userId": "등록자 id(string)",
    "nickname": "등록자 별칭(string)",
    "profileImage": "등록자 프로필 이미지(string, optional)",
    "regdate": "물품 등록 시간(timestamp)",
    "views": "조회수(number)",
    "wishes": "물품을 담은 사용자의 수(number)",
    "chatrooms": "개설된 채팅방의 수(number)",
    "wished": "물품을 조회하는 사용자가 해당 물품을 담았는지 여부(boolean)",
    "chatroomId": "물품을 조회하는 사용자의 해당 물품에 대한 채팅방 id(number, optional)",
    "images(array, optional)": [
        {
            "id": "이미지 id(number)",
            "productId": "물품 id(number)",
            "url": "이미지 url(string)",
            "sequence": "이미지 순서(number)"
        }
    ]
}
```

###### 401 Unauthorized:

-   유효하지 않거나 만료된 토큰.
-   body:

```json
{
    "message": "에러 메세지(string)"
}
```

###### 403 Forbidden:

-   액세스 토큰과 uri상의 userId가 일치하지 않음.

###### 404 Not Found:

-   존재하지 않는 productId.

### `api/v1/users/{user_id}/products_wish`

#### GET

-   사용자가 찜한 물품 목록을 불러온다.

##### Query String:

-   size: 불러올 물품 수(default: 10, number)
-   last: 이전에 불러온 물품 목록의 마지막 product id. 값이 없을 경우 가장 최근의 물품 목록부터 불러온다.(optional, number)

##### Request Header:

```json
{
    "Authorization": "Access Token(string)"
}
```

##### Response:

###### 200 Ok:

-   물품 목록을 정상적으로 불러옴.

```json
{
    "size": "불러온 물품 수(number)",
    "userId": "사용자 id(string)",
    "products": [
        {
            "id": "상품 id(number)",
            "title": "상품 제목(string)",
            "price": "상품 가격(optional, number)",
            "regdate": "등록일자(regdate)",
            "views": "조회수(number)",
            "wishes": "담은 수(number)",
            "chatrooms": "채팅방 수 (number)",
            "thumbnail": "게시글 썸네일 이미지 주소(string, optional)"
        }
    ]
}
```

###### 400 Bad Reqeust:

-   올바르지 않은 요청.
-   body:

```json
{
    "message": "오류 메세지(string)"
}
```

###### 401 Unauthorized:

-   유효하지 않거나 만료된 토큰임.
-   body:

```json
{
    "message": "오류 메세지(string)"
}
```

###### 403 Forbidden:

-   유효한 토큰이나, 권한이 없는 사용자임.

###### 404 Not Found:

-   존재하지 않는 사용자임.

### `api/v1/users/{user_id}/products/{product_id}/wish`

#### POST

-   물품을 찜한다.

##### Reqeust Header:

```json
{
    "Content-Type": "application/json",
    "Authorization": "Access Token(string)"
}
```

##### Response:

###### 200 Ok:

-   물품을 정상적으로 찜함.

###### 400 Bad Request:

-   올바르지 않은 요청.
-   body:

```json
{
    "message": "오류 메세지(string)"
}
```

###### 401 Unauthorized:

-   유효하지 않거나 만료된 토큰임.

###### 403 Forbidden:

-   이미 찜한 상품임.

###### 404 Not Found:

-   존재하지 않는 물품 또는 사용자.

#### DELETE

-   찜한 물품을 취소한다.

##### Request Header:

```json
{
    "Content-Type": "application/json",
    "Authorization": "Access Token(string)"
}
```

##### Response:

###### 200 Ok:

-   정상적으로 찜한 물품을 취소함.

###### 400 Bad Request:

-   올바르지 않은 요청.
-   body:

```json
{
    "message": "오류 메세지(string)"
}
```

###### 401 Unauthorized:

-   유효하지 않거나 만료된 토큰임.

###### 404 Not Found:

-   찜하지 않은 물품.

### `api/v1/user/{user_id}/products/{product_id}`

#### PUT

-   물품의 정보를 수정한다.

#### DELETE

-   물품을 삭제한다.

##### Request Body:

##### Response:

###### 200 Ok:

-   물품을 정상적으로 삭제함.

###### 400 Bad Request:
