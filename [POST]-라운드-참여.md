## [POST] 라운드 참여

<br>
<br>

![라운드참여자목록](https://user-images.githubusercontent.com/55133871/87724608-b6bddd80-c7f6-11ea-89e6-40b12a4a79bd.png)

<br>
<br>

| Method | URL             | 기능                |
| :------: | :-----------------------: | :------------------------------: | 
|  POST  | round/enter | 라운드에 참여할 경우 라운드 참여자 목록에 추가 |

<br>
<br>


### Request Header

```
{
 "Content-Type": "application/json"
}
```

<br>
<br>


### Request Body

```
{
  "user_idx": INT,
  "round_idx": INT
}
```
- 데이터 타입을 적어두었습니다. 상황에 따라 맞는 값을 보내주시면 됩니다.
- user_idx : 사용자 인덱스
- round_idx : 라운드 인덱스

<br>
<br>

### Response

<b>< Success >

```javascript
{
    "status": 200,
    "success": true,
    "message": "라운드 참여자 목록 추가 성공"
}
```

<br>


<b>< Fail >

1. 데이터 누락

```javascript
{
  "status": 400,
  "success": false,
  "message": "필요한 값이 없습니다."
}
```

2. 서버 에러

```javascript
{
  "status": 500,
  "success": false,
  "message": "서버 에러"
}
```

