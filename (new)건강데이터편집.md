# 건강데이터편집

| 메소드 | 경로   | 짧은 설명 |
| ------ | ------ | --------- |
| PUT   | mypage/health/update | 건강데이터편집   |

### 요청 헤더

```json
Content-Type: application/json
token: access-token // 로그인 시 받은 token을 넣어주세요..
```

### 요청 바디

### 건강데이터 편집

```json
{
    "health_id" : "12",
    "relationNm" : "보호자", 
    "gender" : "남", 
    "age" : "25", 
    "height" : "175", 
    "weight" : "70", 
    "cancerNm" : "위암", 
    "stageNm" : "1기", 
    "progressNm" : "치료예정", 
    "disease" : "해당사항 없음", 
    "memo" : "test1"
}
```
### 참고사항
날짜는 변경하여도 처음 입력한 날짜 그대로 입력 => 편집 시 날짜 선택 못하게 가능하면 부탁드리겠습니다. 
### 응답 바디


#### 건강데이터 수정 성공

```json
{
    "status": 200,
    "success": true,
    "message": "회원 건강 정보 수정 성공",
    "data": {
        "fieldCount": 0,
        "affectedRows": 1,
        "insertId": 0,
        "serverStatus": 2,
        "warningCount": 0,
        "message": "(Rows matched: 1  Changed: 0  Warnings: 0",
        "protocol41": true,
        "changedRows": 0
    }
}
```

```json
{
    "status": 600,
    "success": true,
    "message": "DB 오류"
}
```
------
