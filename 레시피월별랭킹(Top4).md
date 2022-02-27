# 레시피 유형
| 메소드 | 경로   | 짧은 설명 |
| ------ | ------ | --------- |
| GET | receipe/month/top | 레시피 월별 랭킹 top4 |

### 요청 헤더

```json
Content-Type: application/json
```

### 요청 바디

### 참고사항


### 응답 바디

#### 좋아요로 상태 변경 성공
```json
{
    "status": 200,
    "success": true,
    "message": "레시피 조회 성공",
    "data": [
        {
            "receipe_id": 23,
            "likesum": 1,
            "receipe_name": "",
            "receipe_img": "",
            "receipe_difficulty": "",
            "receipe_time": "",
            "user_id": ""
        },
        {
            "receipe_id": 1,
            "likesum": 1,
            "receipe_name": "올리브유로 만든 뽀빠이 감바스",
            "receipe_img": null,
            "receipe_difficulty": 3,
            "receipe_time": 25,
            "user_id": null
        },
        {
            "receipe_id": 20,
            "likesum": 1,
            "receipe_name": null,
            "receipe_img": null,
            "receipe_difficulty": null,
            "receipe_time": null,
            "user_id": null
        },
        {
            "receipe_id": 21,
            "likesum": 1,
            "receipe_name": "보현이의 레시피",
            "receipe_img": "https://mysidebucket.s3.ap-northeast-2.amazonaws.com/1643101037447.png",
            "receipe_difficulty": 1,
            "receipe_time": 25,
            "user_id": 1
        }
    ]
}
```

#### 실패


```json
{
    "status": 500,
    "success": false,
    "message": "DB 오류"
}
```
------