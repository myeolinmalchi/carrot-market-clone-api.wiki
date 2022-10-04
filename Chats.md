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

### `api/v1/users/{userId}/chatrooms/{chatroomId}/chats`

#### GET

-   채팅방의 채팅 목록을 불러온다.

##### Query String:

-   last:
-   size:

### `api/v1/users/{userId}/chatrooms/{chatroomId}/ws`

#### GET

-   채팅방과 웹소으로 연결한다.
