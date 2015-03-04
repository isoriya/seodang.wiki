### url : mdev.terracetech.co.kr:3030/seodang

**### Contents**

1.컨텐츠 등록 (단일) 
* URL : contents/registContents (POST)
* PARAM : userSeq(int), contents(string), title(string)

2.컨텐츠 조회 (단일)
* URL : /getContents (GET)
* PARAM : param : contetnsSeq (int)

3.컨텐츠 리스트 조회
* URL : /getContentsList (GET)
* PARAM : param : userSeq (int)