## [GET] 라운드 카드 리스트 조회

<br>
<br>


![라운드카드리스트](https://user-images.githubusercontent.com/55133871/87725961-2cc34400-c7f9-11ea-94e0-036e682aab5a.png)

<br>
<br>


| Method | URL             | 기능                |
| ------ | --------------------------- | ------------------------------------- |
| GET    | round/cardList/:project_idx/:round_idx | 해당 라운드에서 생성된 모든 카드 리스트를 받아온다. |


<br>
<br>



### Request Query

| key          | 설명            | 타입 | 비고     |
| ------------ | --------------- | ---- | -------- |
| :project_idx | 프로젝트 인덱스 | INT  | NOT NULL |
| :round_idx   | 라운드 인덱스   | INT  | NOT NULL |


<br>
<br>


## Response



<b> < Success >

```json
{
    "status": 200,
    "success": true,
    "message": "라운드 카드 정보 출력 성공",
    "data": {
        "project_name": "테스트 프로젝트",
        "round_number": 1,
        "round_purpose": "api 수정",
        "round_time": 10,
        "card_list": [
            {
                "card_idx": 37,
                "card_img": "https://sopt-26-server.s3.ap-northeast-2.amazonaws.com/images/4513468453648.png",
                "card_txt": null,
                "user_img": "https://sopt-26-server.s3.ap-northeast-2.amazonaws.com/images/653125648532564.png"
            },
            {
                "card_idx": 38,
                "card_img": "https://sopt-26-server.s3.ap-northeast-2.amazonaws.com/images/123456789123456.png",
                "card_txt": null,
                "user_img": "https://sopt-26-server.s3.ap-northeast-2.amazonaws.com/images/312456876536465.png"
            }
        ]
    }
}
```
- project_name: 프로젝트 이름
- round_number: 해당 라운드가 몇 라운드인지
- round_purpose: 라운드 목표
- round_time: 라운드 소요 시간
- card_list: 라운드 카드 리스트
- card_idx: 카드 인덱스
- card_img: 카드 이미지
- card_txt: 카드 텍스트
- user_img: 카드를 생성한 유저의 이미지

<br>ㅤ

<b> < Fail >


1. 데이터 누락 

```json
{
    "status": 400,
    "success": false,
    "message": "필요한 값이 없습니다."
}
```