## 
METHOD | PATH | EXPLANATION
---- | ---- | ---- 
GET | /mindmap | 마인드맵 리스트 조회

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
**마인드맵 리스트 가져오기 성공**
```
{
    "status": 200,
    "success": true,
    "message": "마인드맵 리스트 가져오기 성공",
    "data": [
        {
            "MindmapId": 1,
            "title": "SOPT 솝커톤 아이디에이션",
            "start_date": "2020-11-21"
            
        },
        {
            "MindmapId": 2,
            "title": "인적자원관리 과제 아이디에이션",
            "start_date": "2020-05-09"
        },
        {
            "MindmapId": 3,
            "title": "Logistar Summit Forum",
            "start_date": "2020-06-15"  
        }
    ]
}
```
**마인드맵 리스트 가져오기 실패**
```
{
    "status": 400,
    "success": false,
    "message": "마인드맵 리스트가 없습니다."
}
```
**INTERNAL SERVER ERROR**
```
{
    "status": 500,
    "message": "서버 내부 에러"
}
```

