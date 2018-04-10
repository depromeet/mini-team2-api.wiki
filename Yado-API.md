Welcome to the mini-team2-api wiki!

## HOST
http://13.125.232.55:8080/

## API

|이름|method|uri|
|-|-|-|
|[게시판 목록 조회](https://github.com/depromeet/mini-team2-api/wiki/Yado-API#%EA%B2%8C%EC%8B%9C%ED%8C%90-%EB%AA%A9%EB%A1%9D-%EC%A1%B0%ED%9A%8C)|GET|/api/boards|
|[게시판 생성](https://github.com/depromeet/mini-team2-api/wiki/Yado-API#%EA%B2%8C%EC%8B%9C%ED%8C%90-%EC%83%9D%EC%84%B1)|POST|/api/boards|
|[글 목록 조회](https://github.com/depromeet/mini-team2-api/wiki/Yado-API#%EA%B8%80-%EB%AA%A9%EB%A1%9D-%EC%A1%B0%ED%9A%8C)|GET|/api/boards/{boardId}/posts|
|[글 생성](https://github.com/depromeet/mini-team2-api/wiki/Yado-API#%EA%B8%80-%EC%83%9D%EC%84%B1)|POST|/api/boards/{boardId}/posts|
|[글 개별 조회](https://github.com/depromeet/mini-team2-api/wiki/Yado-API#%EA%B8%80-%EA%B0%9C%EB%B3%84-%EC%A1%B0%ED%9A%8C)|GET|/api/boards/{boardId}/posts/{postId}|

### 게시판 목록 조회
#### URI
`GET /api/boards`
#### REQUEST
```
body 없음
```
#### RESPONSE
```json
[
    {
        "id": 1,
        "name": "test",
        "subwayId": 0,
        "image": "string (url)"
    },
    {
        "id": 2,
        "name": "test2",
        "subwayId": 0,
        "image": "string (url)"
    },
    {
        "id": 3,
        "name": "test3",
        "subwayId": 0,
        "image": "string (url)"
    }
]
```

### 게시판 생성
#### URI
`POST /api/boards`
#### REQUEST
```
{
  "name": "게시판 이름" (string)
  "subwayId": 1 (int, 1~22)
}
```
#### RESPONSE
`201 CREATED`
```
없음
```

`400 BAD REQUEST`
```
(미구현)
```

`500 INTERNAL SERVER ERROR`
```
(미구현)
```

### 글 목록 조회
#### URI
`GET /api/boards/{boardId}/posts`
#### REQUEST
```
body 없음
```
#### RESPONSE
```
[
    {
        "id": 1,
        "boardId": 1,
        "title": "?????",
        "content": "?????",
        "latitude": "1",
        "longitude": "2",
        "createdAt": "2018-04-09T16:59:53",
        "openedAt": null,
        "closedAt": null,
        "phone": null,
        "nearestExit": null
    },
    {
        "id": 2,
        "boardId": 1,
        "title": "제목입니다",
        "content": "내용입니다",
        "latitude": null,
        "longitude": null,
        "createdAt": "2018-04-09T17:02:38",
        "openedAt": null,
        "closedAt": null,
        "phone": null,
        "nearestExit": null
    },
    {
        "id": 3,
        "boardId": 1,
        "title": "제목입니다",
        "content": "내용입니다",
        "latitude": null,
        "longitude": null,
        "createdAt": "2018-04-09T17:04:45",
        "openedAt": null,
        "closedAt": null,
        "phone": null,
        "nearestExit": null
    }
]
```

### 글 생성
#### URL
`POST /api/boards/{boardId}/posts`
#### REQUEST
```
{
  "boardId": 1,
  "title": "string",
  "content": "string",
  "latitude": "string, optional",
  "longitude": "string, optional",
  "openedAt": "string",
  "closedAt": "string",
  "phone": "string",
  "nearestExit": "string"
}
```
#### RESPONSE
201 CREATED
```
없음
```

400 BAD REQUEST
```
(미구현)
```

500 INTERNAL SERVER ERROR
```
(미구현)
```

### 글 개별 조회
#### URL
`GET /api/boards/{boardId}/posts/{postId}`
#### REQUEST
```
body 없음
```
#### RESPONSE
200 OK
```
{
    "id": 1,
    "boardId": 1,
    "title": "?????",
    "content": "?????",
    "latitude": "string",
    "longitude": "string",
    "createdAt": "2018-04-09T16:59:53"
    "openedAt": "string",
    "closedAt": "string",
    "phone": "string",
    "nearestExit": "string"
}
```
`400 BAD REQUEST`
```
(미구현)
```

`500 INTERNAL SERVER ERROR`
```
(미구현)
```
