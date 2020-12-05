
METHOD | PATH | EXPLANATION
---- | ---- | ---- 
GET | /mindmap/:mindmapIdx | 마인드맵 상세 조회

### req Header
```
{
    "Content-Type": "application/json"
}
```
### req Body
```
NONE
```

- - - 
### res Body
**마인드맵 하나 조회 성공**
```
{
    "status": 200,
    "success": true,
    "message": "마인드맵 하나 조회 성공입니다",
    "data": [
        {
            "title": "SOPT 솝커톤 아이디에이션",
            "start_date": "2020-11-21T00:00:00.000Z",
            "end_date": "2020-11-28T00:00:00.000Z",
            "contents": "2020년 1일 15일부터 2021년 6월 28일까지 진행되는 프로젝트 아이디에이션 진행중",
            "keywordCount": 4
        }
    ]
}
```
**데이터 누락**

```
{
    "status": 400,
    "success": false,
    "message": "필요한 데이터가 없습니다."
}
```
**INTERNAL SERVER ERROR**
```
{
    "status": 500,
    "success": false,
    "message": "서버 내부 에러"
}
```

