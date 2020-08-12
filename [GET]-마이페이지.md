## [GET] 마이페이지

<br>
<br>

![mypage](https://user-images.githubusercontent.com/55133871/90032988-eb3f8f00-dcf9-11ea-9f54-a001d97c3f32.png)

<br>
<br>

| Method |  URL   |                    기능                     |
| :----: | :-----: | :-----------------------------------------: |
|  GET  | /user/mypage/:user_idx | 마이페이지 화면에서 유저 정보 조회하기 |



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




### Request Query

| key       | 설명             | 타입 | 비고     |
| --------- | ---------------- | ---- | -------- |
| :user_idx | 각 유저의 idx 값 | INT  | NOT NULL |

<br>
<br>

### Response

<br>

<b>< Success >

```javascript
{
    "status": 200,
    "success": true,
    "message": "프로젝트 참여 성공",
    "data": {
        "project_idx": 1
    }
}
```
- project_idx: 프로젝트 인덱스

**ㅤ**

<br>

<b> < Fail >

1. 프로젝트가 진행중인 경우

```javascript
{
  "status": 202,
  "success": false,
  "message": "이미 프로젝트가 진행중입니다."
}
```

2. 데이터 누락

```javascript
{
  "status": 400,
  "success": false,
  "message": "필요한 값이 없습니다."
}
```

3. 잘못된 프로젝트 코드 입력

```javascript
{
  "status": 600,
  "success": false,
  "message": "DB 오류"
}
```

4. 서버 에러

```javascript
{
  "status": 500,
  "success": false,
  "message": "서버 에러"
}
```