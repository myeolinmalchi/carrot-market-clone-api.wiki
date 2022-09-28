## Auth

### `All Requests that require Access Token`

##### Request Header:

```json
{
    "Content-Type": "application/json",
    "Authorization": "Access Token(string)"
}
```

##### Response:

###### 401 Unauthorized

-   유효하지 않거나 만료된 토큰임.

-   Response Body:

```json
{
    "message": "토큰 인증 오류 메세지"
}
```

###### 403 Forbidden

-   유효한 토큰이나, 해당 요청에 대해 접근 권한이 없음(ex. 토큰과 uri상의 userId가 일치하지 않는 경우).
