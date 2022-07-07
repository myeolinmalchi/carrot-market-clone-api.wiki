## Users

### `api/v1/users`

#### POST

-   사용자 정보를 등록한다.

##### Request Header:

```json
{
    "Content-Type": "application/json"
}
```

##### Reqeust Body:

```json
{
    "id": "사용자 아이디(string)",
    "pw": "사용자 비밀번호(string)",
    "email": "사용자 이메일(string)",
    "phone": "사용자 전화번호(string)",
    "name": "사용자 본명(string)",
    "nickname": "사용자 별칭(string)",
    "profileImage": "사용자 프로필 사진 url(string)"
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
    "id": "아이디 유효성 검사 결과(optional, string)",
    "pw": "비밀번호 유효성 검사 결과(optional, string)",
    "email": "이메일 유효성 검사 결과(optional, string)",
    "phone": "전화번호 유효성 검사 결과(optional, string)",
    "name": "본명 유효성 검사 결과(optional, string)",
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
    "phone": "사용자 전화번호(string)",
    "name": "사용자 본명(string)",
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
    "email": "사용자 이메일(string)",
    "phone": "사용자 전화번호(string)",
    "name": "사용자 본명(string)",
    "nickname": "사용자 별칭(string)",
    "profileImage": "사용자 프로필 사진 url(string)"
}
```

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
    "email": "이메일 유효성 검사 결과(optional, string)",
    "phone": "전화번호 유효성 검사 결과(optional, string)",
    "name": "본명 유효성 검사 결과(optional, string)",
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
    "id": "사용자 아이디(string)",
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

-   size: 한 페이지당 불러올 물품 수(default: 4, number)
-   page: 페이지(default: 1, number)

##### Response:

###### 200 Ok:

-   물품 목록을 정상적으로 불러옴.

```json
{
    "page": "현재 페이지(number)",
    "size": "한 페이지당 물품 수(number)",
    "totPage": "총 페이지 수(number)",
    "products": [
        {
            "id": "상품 id(number)",
            "title": "상품 제목(string)",
            "content": "상품 내용(string)",
            "price": "상품 가격(optional, number)",
            "categoryId": "카테고리 id(number)",
            "userId": "등록한 사용자 id(string)",
            "views": "조회수(number)",
            "wishes": "담은 수(number)",
            "images": [
                {
                    "id": "이미지 id(number)",
                    "productId": "상품 id(number)",
                    "url": "이미지 url(string)",
                    "sequence": "이미지 순서(number)"
                }
            ]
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

###### 401 Unauthorized:

-   유효하지 않거나 만료된 토큰임.

###### 403 Forbidden:

-   사용자 아이디 정보가 일치하지 않거나 존재하지 않는 사용자임.

###### 404 Not Found:

-   존재하지 않는 물품임.
