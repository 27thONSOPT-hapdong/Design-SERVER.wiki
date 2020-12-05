## 
METHOD | PATH | EXPLANATION
---- | ---- | ---- 
GET | /mindmap | 마인드맵 리스트 조회

### req Header
```
NONE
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
            "soundIdx": 88,
            "class": "motor",
            "eventdate": "2020-08-17T02:10:35.000Z",
            "sound_userIdx": 1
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

