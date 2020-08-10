## [DELETE] 프로젝트 나가기

<br>
<br>

![나가기](https://user-images.githubusercontent.com/55133871/87724800-04d2e100-c7f7-11ea-96fa-90b5b07ccee8.png)

<br>
<br>

| 메소드 |  경로   | 설명 |
| :----: | :-----: | :--: |
| DELETE | /project/:user_idx/:project_idx | 1라운드 시작 전 라운드를 나갈 경우 프로젝트 참여 명단에서 해당 유저 삭제하기 |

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

| key        | 설명          | 타입 | 비고     |
| ---------- | ------------- | ---- | -------- |
| :user_idx  | 유저 인덱스   | INT  | NOT NULL |
| :project_idx | 프로젝트 인덱스 | INT  | NOT NULL |


<br>
<br>

### Response

<br>

<b> < Success >

```javascript
{
    "status": 200,
    "success": true,
    "message": "프로젝트 참여자 목록에서 삭제 완료"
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

