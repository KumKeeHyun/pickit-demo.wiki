## Login

로그인 요청 

- method: GET
- url : /pickit/login
  - queryParam
    - userId : 사용자ID(정수값)
      - 사용가능한 ID = {1, 2, 3, 4}
- response 

## Article 글

### 글 생성

- method : POST
- url : /pickit/api/article
- contentType : application/json
- requestBody 
```json
{
  "content": "글에 대한 설명 ex)'와! 배도라지 아시는구나!'",
  "items": [
    {"url": "some url..", "content": "url에 대한 간단한 설명.."},
    {"url": "some url..", "content": "url에 대한 간단한 설명.."}
  ]
}
```
- response
```json
{
  "id": 86,
  "content": "와! 배도라지 아시는구나!",
  "likeCnt": 0,
  "items": [
    {
      "id": 87,
      "url": "",
      "content": ""
    },
    {
      "id": 88,
      "url": "",
      "content": ""
    }
  ],
  "createdBy": {
    "id": 1,
    "name": "Kum",
    "role": "ADMIN"
  },
  "createdDate": "2022-01-23T23:07:18.5862552",
  "lastModifiedDate": "2022-01-23T23:07:18.5862552"
}
```

### 글 조회

- method : GET
- url : /pickit/api/article/{articleId}
  - pathVariable : 글ID(정수값)
- response
  - 로그인된 유저가 해당 글에 아이템을 골랐다면
```json
{
  "article": {
    "id": 86,
    "content": "와! 배도라지 아시는구나!",
    "likeCnt": 0,
    "items": [
      {
        "id": 87,
        "url": "",
        "content": ""
      },
      {
        "id": 88,
        "url": "",
        "content": ""
      }
    ],
    "createdBy": {
      "id": 1,
      "name": "Kum",
      "role": "ADMIN"
    },
    "createdDate": "2022-01-23T23:22:41.887988",
    "lastModifiedDate": "2022-01-23T23:22:41.887988"
  },
  "userPick": {
    "picked": false,
    "pickedItemId": null
  }
}
```
  - 로그인된 유저가 해당 글에 아이템을 안골랐다면
```json
{
  "article": {
    ...
  },
  "userPick": {
    "picked": true,
    "pickedItemId": 87
  }
}
```

### 글 페이지네이션

- method : GET
- url : /pickit/api/article
  - queryParam
    - page : 페이지 넘버(정수값)
      - 0부터 시작
      - ex) /pickit/api/article?page=2
    - size : 페이지의 크기(정수값)
      - ex) /pickit/api/article?page=2&size=10

- response
```json

```

### 아이템 픽하기

### 글 좋아요 누르기

### 글 좋아요 취소

## Comment 댓글

