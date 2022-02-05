## [GET] 산 정보 조회

> | 메소드 | 경로 | 짧은 설명 |
> |:--------|:--------:|--------:|
> | GET || 산 정보 조회 |

### 요청 예시
```
{baseURL}
```

### 요청 바디
| key | 설명 | 타입 | 비고 |
|:--------|:--------:|--------:|--------:|
| mid | 산 식별 id| Number| |

```
프론트에서 mid 보내면 백에서 해당 산 정보 넘겨 주세요~
```

### 응답 데이터
| key | 설명 | 타입 | 비고 |
|:--------|:--------:|--------:|--------:|
| _id| 고유식별자| ObjectId| |
| name| 산 이름| String| |
| address| 산 주소| String| |
| mid | 산 식별 id| Number| |
| photo| 산 이미지| Number| |
| content| 산 소개| String| |
| review|한줄평| String| |
| rescue|구조대 연락처| String| |
| warning| 주의점| String| |
| user_guide| 이용안내| String| |


### 성공
```

```

### 실패
```

```