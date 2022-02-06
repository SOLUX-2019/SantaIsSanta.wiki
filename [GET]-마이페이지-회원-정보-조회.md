
> | 메소드 | 경로 | 짧은 설명 |
> |:--------|:--------:|--------:|
> | GET | /api/user/info | 회원 정보 조회|

### 요청 예시
```
{baseURL}/api/user/info
```

### 요청 바디
| key | 설명 | 타입 | 비고 |
|:--------|:--------:|--------:|--------:|
| _id | user _id | ObjectId| |

### 성공(예시)
```
{
    "_id": "61fd3412030d7c761a525d9c",
    "name": "test2019",
    "id": "test2019",
    "password": "$2b$10$IToENgMNYfmPpM8z61CnNeZN3jTlQCpDo8bJLvPhe8s27vF66kAEy",
    "user_info": "test2019",
    "birth": "2000-12-25T00:00:00.000Z",
    "gender": false,
    "__v": 0,
    "token": "eyJhbGciOiJIUzI1NiJ9.NjFmZDM0MTIwMzBkN2M3NjFhNTI1ZDlj.qqe4aPly7ucl-vQRZBIi3RR0KNSApHAyRrLeiRfWmOk",
    "badge_cnt": 0
}
```
### 실패
```
{
    "success": false
```


