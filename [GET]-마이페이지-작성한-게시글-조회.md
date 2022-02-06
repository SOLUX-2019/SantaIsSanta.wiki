## [GET] 마이페이지 작성한 게시글 조회

> | 메소드 | 경로 | 짧은 설명 |
> |:--------|:--------:|--------:|
> | GET | /api/user/post | 마이페이지 작성한 게시글 |

### 요청 예시
```
{baseURL} /api/user/post
```

### 응답
| key | 설명 | 타입 | 비고 |
|:--------|:--------:|--------:|--------:|
| pid| 게시글 id| Number| |
| category|카테고리| string| |
| title|제목| string| |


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
    }
}
```
### 게시글이 없는 경우
```
{
      Success: false,
      message:"해당 유저의 게시글이 없습니다."
}
```
### 실패
```
{ 
     success: false, 
     err 
}
```