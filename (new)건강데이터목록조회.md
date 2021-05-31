## 건강데이터목록조회

| 메소드 | 경로   | 짧은 설명 |
| ------ | ------ | --------- |
| GET   | /mypage/health | 건강데이터목록조회    |

### 요청 헤더

```json
Content-Type: application/json,
token: access-token // 로그인 시 받은 token을 넣어주세요..
```

### 요청 바디
```json
```
### 응답 바디

#### 건강데이터목록조회 성공

```json

{
    "status": 200,
    "success": true,
    "message": "건강 정보 조회 성공",
    "data": [
        {
            "health_id": 1,
            "cancerNm": "위암",
            "stageNm": "1기",
            "progressNm": "치료예정",
            "disease": "해당사항 없음",
            "weight": 70,
            "height": 175,
            "memo": "test1",
            "RegiDate": "21.04.18"
        },
        {
            "health_id": 3,
            "cancerNm": "위암",
            "stageNm": "1기",
            "progressNm": "수술전",
            "disease": "고혈압",
            "weight": 100,
            "height": 150,
            "memo": "건강이 좋아지고 있음",
            "RegiDate": "21.04.18"
        },
        {
            "health_id": 5,
            "cancerNm": "위암",
            "stageNm": "1기",
            "progressNm": "치료예정",
            "disease": "해당사항 없음",
            "weight": 70,
            "height": 175,
            "memo": "test1",
            "RegiDate": "21.04.18"
        },
        {
            "health_id": 2,
            "cancerNm": "위암",
            "stageNm": "1기",
            "progressNm": "수술전",
            "disease": "고혈압",
            "weight": 100,
            "height": 150,
            "memo": "건강이 좋아지고 있음",
            "RegiDate": "21.04.16"
        }
    ]
}
```
####건강데이터목록이 존재하지 않을 때

```json

{
    "status": 200,
    "success": true,
    "message": "입력한 건강 정보가 없습니다.",
    "data": 0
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


