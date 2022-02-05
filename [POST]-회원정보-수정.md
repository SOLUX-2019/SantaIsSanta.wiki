### [POST] 회원정보 수정

> | 메소드 | 경로 | 짧은 설명 |
> |:--------|:--------:|--------:|
> | POST | /api/user/modify | 회원정보 수정 |

### 요청 예시
```
{baseURL}/api/user/modify
```
### 요청 바디
| key | 설명 | 타입 | 비고 |
|:--------|:--------:|--------:|--------:|
| id | 아이디 | String | NN|
| name| 닉네임| String | NN|
| user_info| 한줄 소개| String | NN|
| gender| 성별| bool| 남자:0, 여자:1|
| birth| 생년월일|date| |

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
