## 1 (ex 회원가입)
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
**현재 들리는 소리 정보 가져오기 성공**
```
{
    "status": 200,
    "success": true,
    "message": "현재 소리 정보 가져오기 성공",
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
**현재 들리는 소리 정보 가져오기 실패**
* 컴퓨터에서 소리를 안듣고 있다면 = 5초 안에 저장된 소리가 없음
```
{
    "status": 400,
    "success": false,
    "message": "현재 소리 정보가 없습니다."
}
```
**INTERNAL SERVER ERROR**
```
{
    "status": 500,
    "message": "서버 내부 에러"
}
```

