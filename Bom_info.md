## Bom 기준 정보   
<img src="https://github.com/khj20231204/cmtPersonalProject/blob/main/readmeImg/bom_paint.JPG" style="border:1px solid black;" width="500" height="500" />   
상단 제품 그리드에서 제품을 선택하면 해당 제품을 구성하는 상위 반제품이 BOM 테이블에 나타납니다.   

⛔ 개선 사항   
✔ 등록 : 제품 등록과 BOM 등록은 분리   
✔ 제품과 BOM 각각 엑셀 파일 다운로드 후 다시 등록   
엑셀 파일로 다운로드 후 불러와서 그리드에 적용하는 것까지 구현 했는데 버튼을 클릭해서 DB에 입력하는 과정이 없음.

## BOM 계층 구조   
<img src="https://github.com/khj20231204/cmtPersonalProject/blob/main/readmeImg/bom_next.png" style="border:1px solid black;" width="1000" height="400" />   


```SQL
   SELECT
       ROWNUM AS IDX,
       LEVEL AS BOM_LEVEL,
       CHILD_ITEM_CODE,
        PARENT_PDT_CODE,
        ITEM_TYPE,
        BOM_PRC_TYPE,
        BOM_QTY,
        BOM_UNIT,
        LTRIM(SYS_CONNECT_BY_PATH(CHILD_ITEM_CODE, ' ← '), ' ← ') AS PATH
    FROM BOM
    WHERE USE_YN = 'Y'
    START WITH CHILD_ITEM_CODE = 'FP005'
    CONNECT BY PRIOR PARENT_PDT_CODE = CHILD_ITEM_CODE
    ORDER SIBLINGS BY CHILD_ITEM_CODE
```   

