

> | 메소드 | 경로 | 짧은 설명 |
> |:--------|:--------:|--------:|
> | GET | /community/post/one | 게시글 정보 조회|

### 요청 예시
```
{baseURL} /community/post/one
```

### 요청 바디
| key | 설명 | 타입 | 비고 |
|:--------|:--------:|--------:|--------:|
| pid| 게시글 id| Number| |


### 응답 데이터
| key | 설명 | 타입 | 비고 |
|:--------|:--------:|--------:|--------:|
| title| 게시글 제목| String| |
| pid| 게시글 id| String| |
| wname| 작성자| String| |
| date|작성일자| date| |
| content| 내용| String| |
| category|카테고리| String| |
| image|사진| String| |

### 성공(예시)
```
{
    "_id": "61fffd4d3657f3895dffbcf7",
    "category": "testdata4",
    "title": "네번째 시범데이터 입니다",
    "pid": 4,
    "wname": "testdata",
    "content": "4-test-data",
    "date": "2022-02-06T16:54:37.690Z",
    "__v": 0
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


