## LOT생성
<img src="https://github.com/khj20231204/cmtPersonalProject/blob/main/readmeImg/lot.png" style="border:1px solid black;" width="700" height="400" />   

✳LOT번호 구성  
LOT-20250511-PA-004  >  2025년 05월 11일 PA(도장:PAINT) 공정에서 4번째 생산된 제품   

로트 번호를 생성하는데 공정 부분 팀원와 마찰이 생겼었던 부분이 있습니다. 저는 MTL-011과 WIP007로부터 생산되는 WIP011가 부모 제품이 다르기 때문에 LOT번로를 다르게 줘야한다는 생각이었고, 다른 팀원은 부모제품에 상관없이 같은 PAINT라는 공정의, 같은 라인에, 같은 설비를 통해 WIP011가 생산되므로 LOT번호를 따로 만들 필요가 없다는 의견이였습니다. 만약 MTL-011라는 원자재가 용접과정을 이미 거친 반제품이라면, 그래서 WIP007과 같은 라인에 같은 설비를 거치는 공정으로 처리된다면 팀원의 생각이 정확한 거였습니다. 그리고 2개의 처리를 구별해야 한다면 BOM에서 이미 수정이 이루어져야 하는데, MTL-011에서 WIP011이 되는 순서와 WIP007에서 WIP011이 되는 순서를 구별해서 표기할 방법이 없습니다. 그래서 LOT번호 생성 알고리즘을 제품당 LOT번호가 부여되도록 했습니다. 제품이 생산되는 라인이 정해져있기 때문에 이런 방식이 맞다는 쪽으로 의견이 일치했습니다.  

중복제거 후 제품 코드만 가져오기   
```java
List<String> childPdtCodeList = productionPrcService.selectChildPdtCodeList(pdtCode);
List<String> parentdPdtCodeList = productionPrcService.selectParentdPdtCodeList(pdtCode);
		
Set<String> setCodeArray = new HashSet<>();
setCodeArray.addAll(childPdtCodeList);
setCodeArray.addAll(parentdPdtCodeList);
```   
   
날짜 생성   
```java
LocalDate today = LocalDate.now(); //2025-04-21
String todayStr = today.format(DateTimeFormatter.ofPattern("yyyyMMdd")); //20250421
````   

오늘 날짜에 공정 별 몇 번째인지 순서 가져오기   
```		
LotOrderDTO lotOrderFP = lotService.getLotOrderPrcType(todayStr, "FP");
LotOrderDTO lotOrderPR = lotService.getLotOrderPrcType(todayStr, "PR");
LotOrderDTO lotOrderWE = lotService.getLotOrderPrcType(todayStr, "WE");
LotOrderDTO lotOrderPA = lotService.getLotOrderPrcType(todayStr, "PA");
LotOrderDTO lotOrderAS = lotService.getLotOrderPrcType(todayStr, "AS");
	
int fpInt = lotOrderFP != null ?  lotOrderFP.getMaxSeq() : 0;
int prInt = lotOrderPR != null ?  lotOrderPR.getMaxSeq() : 0;
int weInt = lotOrderWE != null ?  lotOrderWE.getMaxSeq() : 0;
int paInt = lotOrderPA != null ?  lotOrderPA.getMaxSeq() : 0;
int asInt = lotOrderAS != null ?  lotOrderAS.getMaxSeq() : 0;
int mtlInt = 0;
```

LOT번호 생성   
```java		
for(String s : setCodeArray) {

	int orderNum = 0;
	//prcType을 가져온다
	String prcType = productionPrcService.getPrcType(s);
			
	//prcType이 null인 경우 MTL이 된다.
	if(prcType == null) {
		prcType = "IN";
		orderNum = ++mtlInt;
		} else if(prcType.equals("FP")) {
		     orderNum = ++fpInt;
		}else if(prcType.equals("PR")) {
			orderNum = ++prInt;
		}else if(prcType.equals("WE")) {
			orderNum = ++weInt;
		}else if(prcType.equals("PA")) {
			orderNum = ++paInt;
		}else if(prcType.equals("AS")) {
			orderNum = ++asInt;
		}else {
			log.error("Parent 목록에 없는 공정 타입 입니다.");
		}
		
		pdTCodeLotMapping.put(s, makeLotCode(prcType, todayStr, orderNum));
	}
}
```

LOT번호 생성
```java
private String makeLotCode(String prcType, String todayStr, int orderNum) {
				
	String lot = "";

	if(orderNum > 100) {
		lot = "LOT-" + todayStr + "-" + prcType + "-" + orderNum;
	}else if(orderNum >= 10) {
		lot = "LOT-" + todayStr + "-" + prcType + "-0" + orderNum;
	}else if(orderNum >= 1) {
		lot = "LOT-" + todayStr + "-" + prcType + "-00" + orderNum;
	} else{
		log.error("orderType가 0과 음수가 나옴");
	}
	return lot;			
}
```

## SQL 오늘 날짜 공정별 생성 횟수 가져오기
```sql
SELECT
SUBSTR(CHILD_LOT_CODE, 14, 2) AS PRC_TYPE,
	NVL(MAX(TO_NUMBER(SUBSTR(CHILD_LOT_CODE, 17))),0) AS MAX_SEQ
FROM LOT
WHERE CHILD_LOT_CODE LIKE 'LOT-' || #{todayStr} || '-%'
AND SUBSTR(CHILD_LOT_CODE, 14, 2) = #{type}
GROUP BY SUBSTR(CHILD_LOT_CODE, 14, 2)
```
