## 
METHOD | PATH | EXPLANATION
---- | ---- | ---- 
GET | /:mindmapIdx/keyword | 마인드맵 리스트 조회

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
**키워드 리스트 가져오기 성공**
```
{
    "status": 200,
    "success": true,
    "message": "키워드 리스트 가져오기 성공",
    "data": [
        {
            "word": "STORM",            
        },
        {
            "word": "MONGLE",
        }
    ]
}
```
**키워드 리스트 가져오기 성공**
* 존재하는 키워드 리스트가 없을 때
```
{
    "status": 200,
    "success": true,
    "message": "존재하는 키워드 리스트가 없습니다."
}
```
**INTERNAL SERVER ERROR**
```
{
    "status": 500,
    "message": "서버 내부 에러"
}
```

