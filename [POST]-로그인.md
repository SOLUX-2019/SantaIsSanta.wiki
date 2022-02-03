## [POST] 로그인

> | 메소드 | 경로 | 짧은 설명 |
> |:--------|:--------:|--------:|
> | POST | /api/user/login | 로그인 |

### 요청 예시
```
{baseURL}/api/user/login 
```

### 요청 바디
| key | 설명 | 타입 | 비고 |
|:--------|:--------:|--------:|--------:|
| id | 아이디 | String | |
| password | 비밀번호 | String | |

### 성공
```
{ 
    loginSuccess:true, 
    userId:user._id
}
```
### 실패
* 디비에 유저 없는 경우
```
{
     loginSuccess: false,
     message:"제공된 아이디에 해당하는 유저가 없습니다."
}
```
* 비밀번호 틀린 경우
```
{
     loginSuccess:false, 
     message:"비밀번호가 틀렸습니다."
}
```

