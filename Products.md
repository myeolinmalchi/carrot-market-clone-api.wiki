## Products

### `api/v1/products`

#### GET

-   물품 목록을 불러온다.

##### Query String:

-   keyword: 제목 또는 내용에서 찾을 키워드(optional, string)
-   size: 한 페이지당 불러올 물품 수(default: 4, number)
-   page: 페이지(default: 1, number)
-   category: 카테고리 아이디(optional, number)
-   sort: ENUM("price", "regdate", "pricedesc", "regdatedesc") (default: "regdatedesc", enum)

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
                    "url": "이미지 url(number)",
                    "sequence": "이미지 순서(number)"
                }
            ]
        }
    ]
}
```

###### 400 Bad Request:

-   올바르지 못한 요청
-   body :

```json
{
    "message": "오류 메세지(string)"
}
```

#### POST

-   물품을 등록한다.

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
            "url": "이미지 url(number)",
            "sequence": "이미지 순서(number)"
        }
    ],
    "comments": [
        {
            "id": "댓글 id(number)",
            "productId": "물품 id(number)",
            "comment": "댓글 내용(string)",
            "reply": "답글 내용(string, optional)",
            "regdate": "댓글 등록 시간(timestamp)",
            "replydate": "답글 등록 시간(timestamp, optional)"
        }
    ]
}
```

#### PUT

-   물품의 정보를 수정한다.

#### DELETE

-   물품을 삭제한다.

### `api/v1/products/{product_id}/comments`

#### GET

-   물품에 달린 댓글 목록을 불러온다.
