### `api/v1/users/{userId}/chatrooms`

#### GET

-   사용자의 채팅방 목록을 불러온다.

##### Query String

-   size: 한 번에 불러올 채팅방 수(default: 10, number)
-   last: 이전에 불러온 채팅방 목록의 마지막 chatroom id. 값이 없을 경우 가장 최근의 채팅방 목록부터 불러온다.(optional, number)

##### Request Header:

```json
{
    "Authorization": "Access Token(string)"
}
```

##### Response:

###### 200 Ok:

-   채팅방 목록을 정상적으로 불러옴.
-   body:

```json
{
    "size": "불러온 채팅방 수(number)",
    "userId": "사용자 id",
    "chatrooms": [
        {
            "id": "채팅방 id(number)",
            "productId": "물품 id(number)",
            "product": {
                "id": "물품 id(number)",
                "title": "게시글 제목(string)",
                "content": "게시글 내용(string)",
                "price": "물품 가격(number)",
                "regdate": "게시글 등록 시간(timestamp)"
            },
            "seller": {
                "chatroomId": "채팅방 id(number)",
                "userId": "판매자 id(string)",
                "nickname": "판매자 별칭(string)",
                "profileImage": "판매자 프로필 이미지(string, optional)"
            },
            "buyer": {
                "chatroomId": "채팅방 id(number)",
                "userId": "구매자 id(string)",
                "nickname": "구매자 별칭(string)",
                "profileImage": "구매자 프로필 이미지(string, optional)"
            },
            "lastChat": {
                "content": "마지막으로 주고받은 채팅 내용(string)",
                "sendDate": "채팅 보낸 시간(timestamp)"
            }
        }
    ]
}
```

###### 400 Bad Request:

-   잘못된 요청
-   body:

```json
{
    "message": "오류 메세지(string)"
}
```

###### 401 Unauthorized:

-   만료되거나 유효하지 않은 토큰
-   body:

```json
{
    "message": "오류 메세지(string)"
}
```

###### 403 Forbidden:

-   uri와 액세스 토큰의 userId 정보가 일치하지 않음.

###### 404 Not Found:

-   사용자 정보가 존재하지 않음.
-   body:

```json
{
    "message": "오류 메세지(string)"
}
```

### `api/v1/users/{userId}/chatrooms/{chatroomId}`

#### GET

-   단일 채팅방 정보를 불러온다.

##### Request Header:

```json
{
    "Authorization": "Access Token(string)"
}
```

##### Response:

##### 200 Ok:

-   채팅방 정보를 정상적으로 불러옴.
-   body:

```json
{
    "id": "채팅방 id(number)",
    "productId": "상품 id(number)",
    "seller": {
        "chatroomId": "채팅방 id(number)",
        "userId": "판매자 id(string)",
        "nickname": "판매자 별칭(string)",
        "profileImage": "판매자 프로필 이미지(string, optional)"
    },
    "buyer": {
        "chatroomId": "채팅방 id(number)",
        "userId": "구매자 id(string)",
        "nickname": "구매자 별칭(string)",
        "profileImage": "구매자 프로필 이미지(string, optional)"
    },
    "product": {
        "id": "상품 id(number)",
        "content": "게시글 내용(string)",
        "title": "게시글 제목(string)",
        "price": "상품 가격(number, optional)",
        "regdate": "상품 등록 시간(timestamp)",
        "thumbnail": "상품 썸네일 url(string, optional)"
    },
    "lastChat": {
        "chatroomId": "채팅방 id(number)",
        "content": "채팅 내용(string)",
        "sendDate": "채팅 보낸 시간(timestamp)"
    }
}
```

###### 400 Bad Request:

-   잘못된 요청
-   body:

```json
{
    "message": "오류 메세지(string)"
}
```

###### 401 Unauthorized:

-   만료되거나 유효하지 않은 토큰
-   body:

```json
{
    "message": "오류 메세지(string)"
}
```

###### 403 Forbidden:

-   uri와 액세스 토큰의 userId 정보가 일치하지 않음.

###### 404 Not Found:

-   채팅방 정보가 존재하지 않음.

### `api/v1/users/{userId}/chatrooms/{chatroomId}/chats`

#### GET

-   채팅방의 채팅 목록을 불러온다.

##### Query String:

-   last: 마지막 채팅 id(number, optional, 없으면 가장 최신 채팅부터)
-   size: 불러올 채팅 개수(number, default: 10)

##### Request Header:

```json
{
    "Authorization": "Access Token(string)"
}
```

##### Response:

###### 200 Ok:

-   채팅 목록을 정상적으로 불러옴
-   body:

```json
{
    "chatroomId": "채팅방 id(number)",
    "size": "채팅 개수(number)",
    "chats": [
        {
            "id": "채팅 id(number)",
            "chatroomId": "채팅방 id(number)",
            "role": "보낸이(enum(SELLER, BUYER))",
            "content": "채팅 내용(string)",
            "sendDate": "채팅 보낸 시간(timestamp)"
        }
    ]
}
```

###### 400 Bad Request:

-   잘못된 요청
-   body:

```json
{
    "message": "오류 메세지(string)"
}
```

###### 401 Unauthorized:

-   만료되거나 유효하지 않은 토큰
-   body:

```json
{
    "message": "오류 메세지(string)"
}
```

###### 403 Forbidden:

-   uri와 액세스 토큰의 userId 정보가 일치하지 않음.

###### 404 Not Found:

-   채팅방 정보가 존재하지 않음.

### `api/v1/users/{userId}/products/{productId}/chatrooms`

#### POST

-   채팅방을 개설한다.

##### Request Header:

```json
{
    "Authorization": "Access Token(string)"
}
```

##### Response:

###### 201 Created:

-   채팅방을 정상적으로 개설함.
-   body:

```json
{
    "chatroomId": "개설된 채팅방 id"
}
```

###### 400 Bad Request:

-   잘못된 요청
-   body:

```json
{
    "message": "오류 메세지(string)"
}
```

###### 401 Unauthorized:

-   만료되거나 유효하지 않은 토큰
-   body:

```json
{
    "message": "오류 메세지(string)"
}
```

###### 403 Forbidden:

-   uri와 액세스 토큰의 userId 정보가 일치하지 않음.

###### 404 Not Found:

-   상품 정보가 존재하지 않음.
-   body:

```json
{
    "message": "오류 메세지(string)"
}
```

### `ws api/v1/users/{userId}/chats`

#### WebSocket Connection

-   서버와 웹소켓으로 연결한다.

##### Request (현재 서버 미반영. 인증 토큰 없이 사용 가능)

```json
{
    "Authorization": "Access Token(string)"
}
```

##### Message

```json
{
    "message": "메세지 내용(string)",
    "userId": "전송자 id(string)",
    "chatroomId": "채팅방 id(string)"
}
```
