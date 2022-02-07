

> | 메소드 | 경로 | 짧은 설명 |
> |:--------|:--------:|--------:|
> | POST | /community/comment/modify | 댓글 수정|

### 요청 예시
```
{baseURL} /community/comment/modify
```

### 요청 바디
| key | 설명 | 타입 | 비고 |
|:--------|:--------:|--------:|--------:|
| pid| 게시글 id| Number| |
| content| 내용| String| |
| cid| 댓글 id | Number| |

### 성공
```
{
     success: true
}
```
### 실패
```
{ 
     success: false, 
     err 
}
```


