## [GET] 댓글정보 조회

> | 메소드 | 경로 | 짧은 설명 |
> |:--------|:--------:|--------:|
> | GET | /community/comment/info | 댓글 정보 조회|

### 요청 예시
```
{baseURL} /community/comment/info
```

### 요청 바디
| key | 설명 | 타입 | 비고 |
|:--------|:--------:|--------:|--------:|
| pid| post id| Number| |

### 성공(예시)
{
        "_id": "6200a570271fa7088aa83a5b",
        "content": "댓글 수정하기 테스트",
        "cid": 2,
        "wname": "testdata",
        "pid": 1,
        "__v": 0
}
```
... 을 멤버로 갖는 comment object의 배열을 받고 싶습니다..!
```
### 댓글이 없는 경우
```
{
     Success: false,
     message:"댓글이 없습니다."
}
```
### 실패
```
{
     success: false, 
     err
}
```


