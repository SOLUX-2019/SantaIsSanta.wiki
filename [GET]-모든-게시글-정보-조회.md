## [GET] 모든 게시글 정보 조회

> | 메소드 | 경로 | 짧은 설명 |
> |:--------|:--------:|--------:|
> | GET | /community/post/info | 게시판 목록에 필요 |

### 요청 예시
```
{baseURL}/community/post/info
```

### 응답
| key | 설명 | 타입 | 비고 |
|:--------|:--------:|--------:|--------:|
| title| 게시글 제목| String| |
| pid| 게시글 id| String| |
| wname| 작성자| String| |
| content| 내용| String| |
| date|작성일자| date| |
| category|카테고리| String| |
```
...을 멤버로 가지는 post object 배열을 받고 싶습니다 !!! 😁🥰❤
```

### 성공(예시)
```
{
    {
        "_id": "61ffa0fa16a7c113769f2339",
        "category": "자유",
        "title": "카테고리 변경실험",
        "wname": "test2019",
        "date": "2022-02-05T15:00:00.000Z",
        "content": "글 수정하기 테스트",
        "pid": 1,
        "wid": "61fd3412030d7c761a525d9c"
    },
    {
        "_id": "61ffa59a16a7c113769f233a",
        "category": "크루원모집",
        "title": "카테고리 변경실험",
        "wname": "test2019",
        "content": "글 수정하기 테스트",
        "pid": 2,
        "date": "2022-02-07T15:00:00.000Z",
        "wid": "61fd3412030d7c761a525d9c"
    },
    {
        "_id": "61ffb89ae97a5af1d0463ac1",
        "category": "나만아는산",
        "title": "테스트",
        "wname": "ㅅㄷㄴㅅ",
        "content": "test",
        "pid": 3,
        "wid": "61facde6ee36d30823527722",
        "date": "2022-02-06T13:02:20.273Z"
    }
}
```
### 게시글이 없는 경우
```
{
     Success: false,
     message:"게시글이 없습니다."
}
```
### 실패
```
{ 
     success: false, 
     err 
}
```