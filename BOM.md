## BOM 기준 정보   
<img src="https://github.com/khj20231204/cmtPersonalProject/blob/main/readmeImg/bom_paint.JPG" style="border:1px solid black;" width="500" height="500" />   

상단 제품 그리드에서 제품을 선택하면 해당 제품을 구성하는 하위 반제품이 BOM 테이블에 나타납니다.   
*상위(CHILD) ↞ 하위(PARENTS) : 하위 제품이 공정을 거치면 상위 제품이 됨   
*공정은 4단계로 진행 : 압축(PRESSS:PR) ▶ 용접(WELDING:WE) ▶ 도장(PAINT:PA) ▶ 조립(ASSEMBLE:AS)   
   
⛔ 개선 사항   
✔ 등록 : 제품 등록과 BOM 등록은 분리   
✔ 제품과 BOM 각각 엑셀 파일 다운로드 후 다시 등록   
엑셀 파일로 다운로드 후 불러와서 그리드에 적용하는 것까지 구현 했는데 버튼을 클릭해서 DB에 입력하는 과정이 없음.

## BOM 계층 구조   
<img src="https://github.com/khj20231204/cmtPersonalProject/blob/main/readmeImg/bom_next.png" style="border:1px solid black;" width="1000" height="400" />   

▪MTL : 원자재   
▪WIP : 반제품   
▪FP : 완제품   

이 부분은 특히 설계와 데이터 입력에서 공정 팀원과 함께 논의를 많이 했습니다. 처음 생각한 BOM은 단순히 "제품을 만들기 위해 어떤 반제품이 어떤 공정에서 얼마만큼의 양이 필요하다"는 정보만 입력되면 된다고 생각했습니다. 하지만 LOT를 만들기 위해서 공정 과정을 거쳐야 하는데, 이 과정에 대한 순서가 어디에 입력되어야 하는지 몰라서 PROCESS_LINE_MAPPING 이라는 테이블을 만들어서 입력했었습니다. 이렇게 되면 LOT를 만들기 위해서 참조를 해야하는 테이블이 BOM과 PROCESS_LINE_MAPPING, 2개의 테이블이 생기게 되는데 PROCESS_LINE_MAPPING에는 공정의 순서만 입력된 테이블이기 때문에 BOM에 공정 순서의 정보를 넣는다면 굳이 PROCESS_LINE_MAPPING 테이블은 필요가 없게 됩니다. 그렇다면 BOM에 데이터를 어떻게 넣어야하는지가 관건이 되는데 이 부분에서 계층 구조를 생각하게되었습니다.   

## 쿼리문   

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
위에 쿼리는 BOM데이터를 완제품에 맞춰 필요한 하위 제품들의 목록을 보여주도록 작성된 쿼리문입니다.   
☑ LEVEL : 계층의 깊이  
☑ PARENT_PDT_CODE가 공정을 거치면 CHILD_ITEM_CODE이 됨   
☑ SYS_CONNECT_BY_PATH는 계층 쿼리(CONNECT BY)에서 루트부터 현재 노드까지의 경로를 문자열로 출력하는 내장 함수   
   ▪ SYS_CONNECT_BY_PATH(column, 'separator') 사용법   
      column: 경로에 포함시킬 컬럼 / separator': 항목 사이에 넣을 구분자   
☑ LTRIM : 가장 앞에 '←' 표시 삭제   
☑ START WITH: 시작 제품, 위에는 'FP005'가 시작   
   ▪ 완제품으로 시작해야 쿼리 결과에서 완제품 FP005 항목이 가장 위에 나타남   
☑ CONNECT BY PRIOR: PRIOR에 입력된 컬럼 PARENT_PDT_CODE가 다음 행의 CHILD_ITEM_CODE와 같을 때 연결됨   
   ▪ 쿼리의 결과를 밑에서부터 연결되어 상위로 올라가는 식으로 나타내기 위해 가장 위에 완제품을 두고 밑으로 이어지는 연결을 생각함   
☑ ORDER SIBLINGS BY CHILD_ITEM_CODE : 같은 부모를 가진 형제 항목들을 CHILD_ITEM_CODE 기준으로 정렬   