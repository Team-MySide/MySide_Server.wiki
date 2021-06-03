# 건강데이터입력

| 메소드 | 경로   | 짧은 설명 |
| ------ | ------ | --------- |
| POST   | mypage/health/insert | 건강데이터편집   |

### 요청 헤더

```json
Content-Type: application/json
token: access-token // 로그인 시 받은 token을 넣어주세요..
```

### 요청 바디

### 건강데이터 입력

```json
{
    "RegiDate" : "2021-05-31",
    "relationNm" : "보호자", 
    "gender" : "남", 
    "age" : "25", 
    "height" : "175", 
    "weight" : "70", 
    "cancerNm" : "위암", 
    "stageNm" : "1기", 
    "progressNm" : "치료예정", 
    "disease" : "해당사항 없음", 
    "memo" : "test2"
}
```
### 참고사항
입력한 날짜에 데이터가 이미 존재하면 수정 X
### 응답 바디


#### 건강데이터 수정 성공

```json
{
    "status": 200,
    "success": true,
    "message": "회원 건강 정보 입력 성공"
}
```
```json

{
    "status": 200,
    "success": false,
    "message": "회원 건강 정보가 존재합니다."
}
```

```json
{
    "status": 600,
    "success": false,
    "message": "DB 오류"
}
```
------
