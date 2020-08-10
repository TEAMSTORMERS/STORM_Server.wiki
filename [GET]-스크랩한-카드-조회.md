## [GET] 스크랩한 카드 조회

<br>
<br>

![스크랩모아보기](https://user-images.githubusercontent.com/55133871/87727071-377ed880-c7fb-11ea-87fd-aba5b5bca013.png)


<br>
<br>


| Method | URL             | 기능                |
| ------ | -------------------------- | ------------------------------------------------------------ |
| GET    | /project/finalScarpList/:user_idx/:project_idx | 해당 프로젝트에서 스크랩한 모든 카드 리스트 출력 |



<br>
<br>


### Request Query

| key          | 설명            | 타입 | 비고     |
| ------------ | --------------- | ---- | -------- |
| :user_idx    | 유저 인덱스     | INT  | NOT NULL |
| :project_idx | 프로젝트 인덱스 | INT  | NOT NULL |


<br>
<br>


### Response


<b> < Success > </b>

```json
{
    "status": 200,
    "success": true,
    "message": "최종 정리 뷰 라운드 별 모든 정보 받아오기 성공.",
    "data": {
        "project_name": "테스트 프로젝트",
        "scrap_count": 2,
        "card_item": [
            {
                "card_idx": 24,
                "card_img": "https://sopt-26-server.s3.ap-northeast-2.amazonaws.com/images/4651329876525.png",
                "card_txt": ""
            },
            {
                "card_idx": 37,
                "card_img": "https://sopt-26-server.s3.ap-northeast-2.amazonaws.com/images/3654689784515.png",
                "card_txt": ""
            }
        ]
    }
}
```
+ project_name: 프로젝트 제목
+ scrap_count: 해당 프로젝트에서 스크랩한 카드 수
+ card_item: 스크랩한 카드 리스트
+ card_idx: 카드 인덱스
+ card_img: 카드 이미지
+ card_txt: 카드 텍스트

<br>

<b> < Fail > <b>


1. 데이터 누락 

```json
{
    "status": 400,
    "success": false,
    "message": "필요한 값이 없습니다."
}
```