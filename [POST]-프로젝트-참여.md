## [POST] 프로젝트 참여

<br>
<br>

![enterProject](https://user-images.githubusercontent.com/55133871/90498635-86fe4e80-e183-11ea-931c-07b798875f83.png)

<br>
<br>

| Method |  URL   |                    기능                     |
| :----: | :-----: | :-----------------------------------------: |
|  POST  | /project/enter | 해당 프로젝트에 참여하기 |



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

```javascript
{
  "user_idx": INT,
  "project_code": STRING
}
```
* 데이터 타입을 적어두었습니다. 상황에 따라 맞는 값을 보내주시면 됩니다.
* user_idx : 사용자 인덱스
* project_code : 프로젝트 참여 코드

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

2. 1라운드 세팅이 안 된 경우

```javascript
{
  "status": 409,
  "success": false,
  "message": "지금은 호스트가 준비 중입니다."
}
```

3. 데이터 누락

```javascript
{
  "status": 400,
  "success": false,
  "message": "필요한 값이 없습니다."
}
```

4. 잘못된 프로젝트 코드 입력

```javascript
{
  "status": 600,
  "success": false,
  "message": "DB 오류"
}
```

5. 서버 에러

```javascript
{
  "status": 500,
  "success": false,
  "message": "서버 에러"
}
```