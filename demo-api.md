# Table of Contents
- [H2](#H2)
- [Login](#Login)
- [Article](#Article-글)
  - [글 생성](#글-생성)
  - [글 조회](#글-조회)
  - [글 페이지네이션](#글-페이지네이션)
  - [아이템 픽하기](#아이템-픽하기)
  - [아이템 투표 통계 보기](#아이템-투표-통계-보기)
  - [글 좋아요 누르기](#글-좋아요-누르기)
  - [글 좋아요 취소](#글-좋아요-취소)
  - [글 좋아요 개수 없데이트](#글-좋아요-개수-없데이트)
- [Comment](#Comment-댓글)
  - [댓글 쓰기](#댓글-쓰기)
  - [대댓글 쓰기](#대댓글-쓰기)
  - [댓글 조회](#댓글-조회)
  - [대댓글 조회](#대댓글-조회)

## H2

데이터베이스 보고싶다면 웹브라우저에서 접속해서 확인하는 용도.

- url : /pickit/h2

![image](https://user-images.githubusercontent.com/44857109/150758344-e9229a45-bc8b-4c4b-9439-85d39f48514b.png)

## Login

로그인 요청. 이후 모든 요청에 인증정보가 필요하기 때문에 이 API를 꼭 호출해야 함. Guest 사용자 같은 것은 없음.

- method: GET
- url : /pickit/login
  - queryParam
    - userId : 사용자ID(정수값)
- response : 로그인한 유저 정보
```json
{
  "id": 1,
  "name": "Kum",
  "role": "ADMIN"
}
```

## Article 글

### 글 생성

- method : POST
- url : /pickit/api/article
- contentType : application/json
- requestBody
  - 이미지일 때 
```json
{
  "content": "글에 대한 설명 ex)'와! 배도라지 아시는구나!'",
  "items": [
    {"url": "http://some.url.com/1", "itemType": "image", "content": "url에 대한 간단한 설명.."},
    {"url": "http://some.url.com/2", "itemType": "image", "content": "url에 대한 간단한 설명.."}
  ]
}
```
  - 유튜브 영상일 때
```json
{
  "content": "글에 대한 설명 ex)'와! 배도라지 아시는구나!'",
  "items": [
    {"url": "http://youtube.com/1", "itemType": "youtube", "content": "url에 대한 간단한 설명.."},
    {"url": "http://youtube.com/2", "itemType": "youtube", "content": "url에 대한 간단한 설명.."}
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
      "url": "http://some.url.com/1",
      "itemType": "image",
      "content": "url에 대한 간단한 설명.."
    },
    {
      "id": 88,
      "url": "http://some.url.com/2",
      "itemType": "image",
      "content": "url에 대한 간단한 설명.."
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
        "url": "http://some.url.com/1",
        "itemType": "image",
        "content": "url에 대한 간단한 설명.."
      },
      {
        "id": 88,
        "url": "http://some.url.com/2",
        "itemType": "image",
        "content": "url에 대한 간단한 설명.."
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
  - ?page=20&size=1
```json
{
  "content": [
    {
      "article": {
        "id": 86,
        "content": "와! 배도라지 아시는구나!",
        "likeCnt": 0,
        "items": [
          {
            "id": 87,
            "url": "http://some.url.com/1",
            "itemType": "image",
            "content": "url에 대한 간단한 설명.."
          },
          {
            "id": 88,
            "url": "http://some.url.com/2",
            "itemType": "image",
            "content": "url에 대한 간단한 설명.."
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
        "picked": true,
        "pickedItemId": 87
      }
    }
  ],
  "pageable": {
    "sort": {
      "empty": true,
      "sorted": false,
      "unsorted": true
    },
    "offset": 20,
    "pageNumber": 20,
    "pageSize": 1,
    "paged": true,
    "unpaged": false
  },
  "last": true,
  "totalElements": 21,
  "totalPages": 21,
  "size": 1,
  "number": 20,
  "sort": {
    "empty": true,
    "sorted": false,
    "unsorted": true
  },
  "first": false,
  "numberOfElements": 1,
  "empty": false
}
```

### 아이템 픽하기

- method : PUT
- url : /pickit/api/article/{articleId}/pick/{itemId}
  - pathVariable 
    - articleId : 글ID(정수값)
    - itemId : 아이템ID(정수값)
- response
  - `200 OK` 만 보내주고 Body는 비어있음.

### 아이템 투표 통계 보기

각 아이템이 얼마나 픽되었는지 카운트값 반환. 투표 통계 API를 호출하기 전에 아이템을 픽하지 않았다면 오류남.

- method : GET
- url : /pickit/api/article/{articleId}/pick/stat
  - pathVariable 
    - articleId : 글ID(정수값)
- response
```json
{
  "articleId": 6,
  "itemPickedCnts": [
    {
      "itemId": 7,
      "pickedCnt": 1
    },
    {
      "itemId": 8,
      "pickedCnt": 0
    },
    {
      "itemId": 9,
      "pickedCnt": 0
    }
  ]
}
```

### 글 좋아요 누르기

- method : PUT
- url : /pickit/api/article/{articleId}/like
  - pathVariable 
    - articleId : 글ID(정수값)
- response
  - `200 OK` 만 보내주고 Body는 비어있음.

### 글 좋아요 취소

- method : DELETE
- url : /pickit/api/article/{articleId}/like
  - pathVariable 
    - articleId : 글ID(정수값)
- response
  - `200 OK` 만 보내주고 Body는 비어있음.

### 글 좋아요 개수 없데이트

한 사람이 좋아요 누를때마다 article 테이블 접근해서 좋아요 수를 갱신하는 것은 비효율적 -> 배치형식으로 한번에 없데이트해야 함.

Spring Batch 같은 도구 써야 하는데 데모이기 때문에 따로 배치 없데이트하는 api 만들어둠.

앞선 api에서 좋아요를 눌렀더라도 이 api를 호출하지 않으면, 조회할 때 좋아요 개수가 안늘어있음.

- method : PUT
- url : /pickit/api/article/batch-update-like-count
- response
  - `200 OK` 만 보내주고 Body는 비어있음.

## Comment 댓글

기본적으로 아이템을 고른 사람만 댓글 달기 가능. 아닌 사람이 api 호출하면 오류 리턴.

댓글 깊이는 2가 최대인 걸로 설정함. -> 댓글, 대댓글만 있음.

### 댓글 쓰기

- method : POST
- url : /pickit/api/article/{articleId}/comment
- contentType : application/json
- requestBody 
```json
{
  "content": "와! 침착맨!!"
}
```
- response
```json
{
  "id": 89,
  "content": "와! 침착맨!!",
  "pickedItemId": 87,
  "createdBy": {
    "id": 1,
    "name": "Kum",
    "role": "ADMIN"
  },
  "createdDate": "2022-01-23T23:42:11.1832593"
}
```

### 대댓글 쓰기

- method : POST
- url : /pickit/api/article/{articleId}/comment/{commentId}/reply
- contentType : application/json
- requestBody 
```json
{
  "content": "와! 옥냥이!!"
}
```
- response
```json
{
  "id": 90,
  "content": "와! 옥냥이!!",
  "pickedItemId": 87,
  "createdBy": {
    "id": 1,
    "name": "Kum",
    "role": "ADMIN"
  },
  "createdDate": "2022-01-23T23:45:29.1713604"
}
```

### 댓글 조회

페이지네이션 형식으로 반환.

- method : GET
- url : /pickit/api/article/{articleId}/comment
- response 
```json
{
  "content": [
    {
      "id": 89,
      "content": "와! 침착맨!!",
      "pickedItemId": 87,
      "createdBy": {
        "id": 1,
        "name": "Kum",
        "role": "ADMIN"
      },
      "createdDate": "2022-01-23T23:45:07.238999"
    }
  ],
  "pageable": {
    "sort": {
      "sorted": false,
      "unsorted": true,
      "empty": true
    },
    "pageSize": 20,
    "pageNumber": 0,
    "offset": 0,
    "paged": true,
    "unpaged": false
  },
  "totalElements": 1,
  "totalPages": 1,
  "last": true,
  "size": 20,
  "number": 0,
  "sort": {
    "sorted": false,
    "unsorted": true,
    "empty": true
  },
  "first": true,
  "numberOfElements": 1,
  "empty": false
}
```

### 대댓글 조회

일반 배열로 반환.

- method : GET
- url : /pickit/api/article/{articleId}/comment/{commentId}/reply
- response
```json
[
  {
    "id": 90,
    "content": "와! 옥냥이!!",
    "pickedItemId": 87,
    "createdBy": {
      "id": 1,
      "name": "Kum",
      "role": "ADMIN"
    },
    "createdDate": "2022-01-23T23:45:29.17136"
  }
]
```