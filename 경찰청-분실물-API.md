예시: `http://apis.data.go.kr/1320000/LostGoodsInfoInqireService/getLostGoodsInfoAccToClAreaPd?serviceKey=NWOxLHFs7YrxdPu2caTYxawT1IP1aY%2B2aL7UKm2IuwSuoUYaMLvPxScxP4CeFl%2Fs5vMLnVzKnjAVqqkqNVznMw%3D%3D&START_YMD=20200101&END_YMD=20200601&LST_LCT_CD=LCA000&pageNo=3&numOfRows=10000`
<br>

`http://apis.data.go.kr/1320000/LostGoodsInfoInqireService/getLostGoodsInfoAccToClAreaPd?`+다음에 하나씩 밑에 인자 추가
<br>
`serviceKey`=인증키<br>
`&PRDT_CL_CD_01=`대분류(없어도 됨)<br>
`&PRDT_CL_CD_02=`소분류(없어도 됨)<br>
`&START_YMD=`시작날짜<br>
`&END_YMD=`끝날짜<br>
`&LST_LCT_CD=LCA000`(위치정보: LCA000은 모든 위치인 듯)<br>
`&pageNo=`페이지번호<br>
`&numOfRows=`한번에 보여줄 개체수<br>

20200101-20200602까지 LCA000의 분실물 &pageNo=3&numOfRows=10000을 불러온다 하면
<br>
27990개가 검색 되는데 10000개 단위로 출력하니까 20001~27990까지의 물건을 보여줌.

`<item>`<br>
`<atcId>L2020010100000013</atcId>`<br>
`<lstPlace>종각역</lstPlace>`<br>
`<lstPrdtNm>지갑(루이까뜨즈)</lstPrdtNm>`<br>
`<lstSbjt>지갑(루이까뜨즈)(브라운(갈)색)을 분실하였습니다.</lstSbjt>`<br>
`<lstYmd>2020-01-01</lstYmd>`<br>
`<prdtClNm>지갑 > 남성용 지갑</prdtClNm>`<br>
`<rnum>27989</rnum>`<br>
`</item>`<br>

