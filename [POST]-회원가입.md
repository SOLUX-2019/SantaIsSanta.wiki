### [POST] 회원가입

> | 메소드 | 경로 | 짧은 설명 |
> |:--------|:--------:|--------:|
> | POST | /api/user/register | 회원가입 |

### 요청 예시
```
{baseURL}/api/user/register
```
### 요청 바디
| key | 설명 | 타입 | 비고 |
|:--------|:--------:|--------:|--------:|
| id | 아이디 | String | NN|
| password| 비밀번호| String | NN|
| name| 닉네임| String | NN|
| user_info| 한줄 소개| String | NN|
| gender| 성별| bool| 남자:0, 여자:1|
| birth| 생년월일|date| |
| image| 프로필사진 || |

### 성공
```
{
    success: true
}
```
### 실패
* 이미 존재하는 아이디
```
{   success: false, 
    err
}
```
