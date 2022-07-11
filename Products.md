## Products

### `api/v1/products`

#### GET

-   물품 목록을 불러온다.

##### Query String:

-   keyword: 제목 또는 내용에서 찾을 키워드(optional, string)
-   size: 불러올 물품 수(default: 10, number)
-   category: 카테고리 아이디(optional, number)
-   sort: ENUM("price", "regdate", "pricedesc", "regdatedesc") (default: "regdatedesc", string)
-   last: 이전에 불러온 물품 목록의 마지막 product id. 값이 없을 경우 가장 최근의 물품 목록부터 불러온다.(optional, number)

##### Response:

###### 200 Ok:

-   물품 목록을 정상적으로 불러옴.
-   body:

```json
{
    "keyword": "검색 키워드(optional, string)",
    "size": "불러온 물품 수(number)",
    "category": "카테고리 아이디(optional, number)",
    "products": [
        {
            "id": "상품 id(number)",
            "title": "상품 제목(string)",
            "content": "상품 내용(string)",
            "price": "상품 가격(number, optional)",
            "categoryId": "카테고리 id(number)",
            "userId": "등록한 사용자 id(string)",
            "regdate": "등록일자(timestamep)",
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
    "regdate": "등록일자(timestamp)",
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

### `api/v1/products/{product_id}/view`

#### POST

-   물품의 조회수를 1만큼 증가시킨다.

##### Response:

###### 200 Ok:

-   조회수를 정상적으로 증가시킴.

###### 404 Not Found:

-   존재하지 않는 물품.

-   존재하지 않는 물품.
