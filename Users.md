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
    "id": "사용자 아이디",
    "pw": "사용자 비밀번호",
    "email": "사용자 이메일",
    "phone": "사용자 전화번호",
    "name": "사용자 본명",
    "nickname": "사용자 별칭"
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
    "id": "아이디 유효성 검사 결과",
    "pw": "비밀번호 유효성 검사 결과",
    "email": "이메일 유효성 검사 결과",
    "phone": "전화번호 유효성 검사 결과",
    "name": "본명 유효성 검사 결과",
    "nickname": "별칭 유효성 검사 결과"
}
```

-   유효성 검사에서 통과한 항목은 값이 비어있음.

###### 400 Bad Request

-   올바르지 않은 요청.
-   body:

```json
{
    "message": "오류 메세지"
}
```

### `api/v1/users/{user_id}`

#### GET

-   사용자 정보를 불러온다.

##### Reqeust Header:

```json
{
    "Content-Type": "application/json",
    "Authorization": "Access Token"
}
```

##### Response:

###### 200 Ok:

-   사용자 정보를 정상적으로 불러옴.
-   body:

```json
{
    "id": "사용자 아이디",
    "email": "사용자 이메일",
    "phone": "사용자 전화번호",
    "name": "사용자 본명",
    "nickname": "사용자 별칭"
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
    "Authorization": "Access Token"
}
```

##### Request Body:

```json
{
    "pw": "사용자 비밀번호",
    "email": "사용자 이메일",
    "phone": "사용자 전화번호",
    "name": "사용자 본명",
    "nickname": "사용자 별칭"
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
    "message": "오류 메세지"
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
    "pw": "비밀번호 유효성 검사 결과",
    "email": "이메일 유효성 검사 결과",
    "phone": "전화번호 유효성 검사 결과",
    "name": "본명 유효성 검사 결과",
    "nickname": "별칭 유효성 검사 결과"
}
```

#### DELETE

-   사용자 정보를 삭제한다.

##### Reqeust Header:

```json
{
    "Content-Type": "application/json",
    "Authorization": "Access Token"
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

### `api/v1/users/{user_id}/products`

#### GET

-   사용자가 등록한 물품 목록을 불러온다.

##### Query String:

-   size: 한 페이지당 불러올 물품 수(default: 4)
-   page: 페이지(default: 1)

##### Response:

###### 200 Ok:

-   물품 목록을 정상적으로 불러옴.

```json
{
    "page": "현재 페이지",
    "size": "한 페이지당 물품 수",
    "totPage": "총 페이지 수",
    "products": []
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
    "Authorization": "Access Token"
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

### `api/v1/users/{user_id}/products/{product_id}/comments`

#### POST

-   물품에 댓글을 남긴다.

### `api/v1/users/{user_id}/comments/{comment_id}/reply`

#### POST

-   댓글에 답글을 남긴다.
