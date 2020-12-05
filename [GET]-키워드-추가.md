
METHOD | PATH | EXPLANATION
---- | ---- | ---- 
GET | /keyword/:mindmapIdx | 마인드맵 상세 조회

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
**키워드 추가**
```
{
    "status": 200,
    "success": true,
    "message": "키워드 추가 성공입니다.",
    "data": [
        {
            "word": "STORM",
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

