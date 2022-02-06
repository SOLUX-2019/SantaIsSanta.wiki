

> | 메소드 | 경로 | 짧은 설명 |
> |:--------|:--------:|--------:|
> | POST | /community/post/modify | 게시글 수정|

### 요청 예시
```
{baseURL} /community/post/modify
```

### 요청 바디
| key | 설명 | 타입 | 비고 |
|:--------|:--------:|--------:|--------:|
| pid| 게시글 id| Number| |
| title| 게시글 제목| String| |
| wname| 작성자| String| |
| content| 내용| String| |
| date|작성일자| date| |
| category|카테고리| String| |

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


