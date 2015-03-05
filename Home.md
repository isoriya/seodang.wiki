### url : mdev.terracetech.co.kr:3030/seodang

**### Contents**

1.컨텐츠 등록 (단일) 
* URL : contents/registContents (POST)
* PARAM : userSeq(int), contents(string), title(string)

2.컨텐츠 조회 (단일)
* URL : /getContents (GET)
* PARAM : param : contetnsSeq (int)
* RESULT : {
    "resultCode": "200",
    "contents": {
        "contents": "데이고 데이고",
        "title": "데이고제목",
        "contentsSeq": 62,
        "userSeq": 1
    }
}

3.컨텐츠 리스트 조회
* URL : /getContentsList (GET)
* PARAM : param : userSeq (int)
* RESULT : `{"resultCode": "200",`
    `"contentsList": [`
        `{`
            `"title": "데이고제목",`
            `"contentsSeq": 62,`
            `"userSeq": 1`
        `},`
        `{`
            `"title": "1asdfasdf",`
            `"contentsSeq": 63,`
            `"userSeq": 1`
        `},`
        `{`
            `"title": "asdfasdf",`
            `"contentsSeq": 64,`
            `"userSeq": 1`
        `},`
        `{`
            `"title": "테스트 제목입니다. ",`
            `"contentsSeq": 65,`
            `"userSeq": 1`
        `},`
        `{`
            `"title": "테스트",`
            `"contentsSeq": 66,`
            `"userSeq": 1`
        `},`
        `{`
            `"title": "제목입니다",`
            `"contentsSeq": 68,`
            `"userSeq": 1`
        `}`
    `]`
`}`

4.컨텐츠 수정 (단일)
* URL : /modifyContents (POST)
* PARAM : param : contentsSeq(int), contents(string), title(string)
* RESULT : {
    "resultCode": "200",
    "contentsSeq": 68
}

5.컨텐츠 삭제 (단일)
* URL : /deleteContents (POST)
* PARAM : param : contentsSeq(int)
* RESULT : {
    "resultCode": "200"
}