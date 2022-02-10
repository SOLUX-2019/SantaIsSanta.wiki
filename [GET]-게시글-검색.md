## [GET] 모든 게시글 정보 조회

> | 메소드 | 경로 | 짧은 설명 |
> |:--------|:--------:|--------:|
> | GET | /community/post/search | 게시글 검색 |

### 요청 예시
```
{baseURL}/community/post/search
```

### 응답
| key | 설명 | 타입 | 비고 |
|:--------|:--------:|--------:|--------:|
| title| 게시글 제목| String| |
| category|카테고리| String| |


### 성공(예시)
```
{
        "_id": "620216c27c1b5a7438896952",
        "category": "자유",
        "title": "게시판 폭 체크",
        "pid": 31,
        "wname": "test58",
        "date": "2022-02-08T07:07:46.359Z",
        "content": "<p>text here ~</p>",
        "__v": 0
}
```
### 게시글이 없는 경우
```
{
     Success: false,
     message:"검색 키워드에 해당하는 게시글이 없습니다."
}
```
### 실패
```
{ 
     success: false, 
     err 
}
```