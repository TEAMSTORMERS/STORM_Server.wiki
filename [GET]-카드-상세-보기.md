## [GET] 카드 상세 보기

<br>
<br>

![상세보기](https://user-images.githubusercontent.com/55133871/87726504-1b2e6c00-c7fa-11ea-95eb-f8732bcededc.png)

<br>
<br>

| Method | URL             | 기능                |
| :------: | :-----------------------: | :------------------------------: |
| GET    | /card/memo/:user_idx/:card_idx | 해당 카드의 정보들을 가져온다. |


<br>
<br>


### Request Query

| key       | 설명        | 타입 | 비고     |
| --------- | ----------- | ---- | -------- |
| :user_idx | 유저 인덱스 | INT  | NOT NULL |
| :card_idx | 카드 인덱스 | INT  | NOT NULL |


<br>
<br>


## Response



<b> < Success >

```json
{
    "status": 200,
    "success": true,
    "message": "카드 상세 정보 조회 성공",
    "data": {
        "card_idx": 15,
        "card_img": "https://sopt-26-server.s3.ap-northeast-2.amazonaws.com/images/11111456657411.png",
        "card_txt": null,
        "memo_content": "처음에 카드를 클릭했을 때는 메모가 없기 때문에 null을 반환합니다.",
        "user_img": "https://sopt-26-server.s3.ap-northeast-2.amazonaws.com/images/12386962563254.png"
        "scrap_flag": 0
    }
}
```
- card_idx: 카드 인덱스
- card_img: 카드 이미지(텍스트가 있으면 이미지는 null)
- card_txt: 카드 텍스트(이미지가 있으면 텍스트는 null)
- memo_content: 메모 내용
- user_img: 카드를 작성한 유저 이미지
- scrap_flag: 스크랩이 되어 있으면 1, 되어있지 않다면 0

<br>

<b> < Fail >


1. 데이터 누락

```json
{
    "status": 400,
    "success": false,
    "message": "필요한 값이 없습니다."
}
```