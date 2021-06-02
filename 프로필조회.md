## 건강데이터목록조회

| 메소드 | 경로   | 짧은 설명 |
| ------ | ------ | --------- |
| GET   | /mypage/profile | 프로필조회   |

### 요청 헤더

```json
Content-Type: application/json,
token: access-token // 로그인 시 받은 token을 넣어주세요..
```

### 요청 바디
```json
```
### 응답 바디

#### 프로필조회 성공

```json
{
    "status": 200,
    "success": true,
    "message": "프로필 조회 성공",
    "data": {
        "nickname": "ing",
        "email": "test@naver.com",
        "phone": "010-1111-2222"
    }
}
```
#### DB 오류

```json
{
    "status": 600,
    "success": false,
    "message": "DB 오류 입니다"
}
```

#### INTERNAL_SERVER_ERROR

```json
{
    "status": 500,
    "success": false,
    "message": "내부 서버 오류 입니다"
}
```
