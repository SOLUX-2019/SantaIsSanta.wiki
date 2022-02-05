### [GET] 회원정보수정페이지 회원 정보 조회

> | 메소드 | 경로 | 짧은 설명 |
> |:--------|:--------:|--------:|
> | GET | /auth | 회원정보 조회 |

### 요청 예시
```
{baseURL}/auth
```
### 성공
```
{
        _id: req.user._id,
        isAuth: true,
        id: req.user.id,
        user_info: req.user.user_info,
        name: req.user.name,
        birth:req.user.birth,
        gender:req.user.gender,
        image: req.user.image
}
```
### 실패
```

```
