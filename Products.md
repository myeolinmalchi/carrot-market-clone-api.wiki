## Products

### `api/v1/products`

#### GET

-   물품 목록을 불러온다.

##### Query String:

-   keyword: 제목 또는 내용에서 찾을 키워드(optional, string)
-   size: 한 페이지당 불러올 물품 수(default: 4, number)
-   page: 페이지(default: 1, number)
-   category: 카테고리 아이디(optional, number)
-   sort: ENUM("price", "regdate", "pricedesc", "regdatedesc") (default: "regdatedesc", string)

##### Response:

###### 200 Ok:

-   물품 목록을 정상적으로 불러옴.
-   body:

```json
{
    "keyword": "검색 키워드(optional, string)",
    "page": "현재 페이지(number)",
    "size": "한 페이지당 물품 수(number)",
    "category": "카테고리 아이디(optional, number)",
    "totPage": "총 페이지 수(number)",
    "products": [
        {
            "id": "상품 id(number)",
            "title": "상품 제목(string)",
            "content": "상품 내용(string)",
            "price": "상품 가격(number, optional)",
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

###### 400 Bad Request:

-   올바르지 않은 요청
-   body :

```json
{
    "message": "오류 메세지(string)"
}
```

#### POST

-   물품을 등록한다.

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
    "title": "물품 제목(string)",
    "content": "물품 내용(string)",
    "price": "물품 가격(optional, number)",
    "categoryId": "카테고리 id(number)",
    "userId": "등록할 사용자 id(string)",
    "images": [
        {
            "url": "이미지 url(string)",
            "sequence": ""
        }
    ]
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
    "price": "물품 가격 유효성 검사 결과(optional, string)"
}
```

-   유효성 검사를 통과한 항목은 값이 비어있음.
-   카테고리 id, 사용자 id, 이미지 리스트는 유효성 검사를 하지 않음.

### `api/v1/products/{product_id}`

#### GET

-   단일 물품의 정보를 불러온다.

##### Response:

```json
{
    "id": "상품 id(number)",
    "title": "상품 제목(string)",
    "content": "상품 내용(string)",
    "price": "상품 가격(number, optional)",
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
```

#### PUT

-   물품의 정보를 수정한다.

#### DELETE

-   물품을 삭제한다.

### `api/v1/products/{product_id}/view`

#### POST

-   물품의 조회수를 1만큼 증가시킨다.

##### Response:

###### 200 Ok:

-   조회수를 정상적으로 증가시킴.

###### 404 Not Found:

-   존재하지 않는 물품.
