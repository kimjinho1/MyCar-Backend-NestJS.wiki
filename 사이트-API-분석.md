# 분석
# 2.8, 2.11, 2.12, 2.13, 2.14 API 더 알아봐야됨 
# 2.6 의 choiceOptionGroupCodes 정말 궁금  

## 1. 차종 선택 페이지
### 주요 API들(모두 GET)  
1. [/menus](https://www.hyundai.com/kr/ko/gw/common/v1/common/gnb/menus/M?siteType=H&imageSectionCode=01)  
응답: 모든 차 종류  

## 2. 차량 구성 선택 페이지
### 주요 API들(모두 GET)  
1. [/car/car-code/info?](https://www.hyundai.com/kr/ko/gw/product/v1/product/car/car-code/info?carCode=CN12&imageSectionCode=01)  
쿼리: 차량 모델  
응답: 차 이름, 자동차 최저 가격  

2. [/model-filters?](https://www.hyundai.com/kr/ko/gw/product/v1/product/model-filters/NX05?carCode=NX05&carPurposeCode=J&carEnginCode=D&carBodyCode=J&carMissionCode=&carDriveCode=&carInteriorSpaceCode=&carLoadCode=&carVersionCode=&siteTypeCode=H)  
쿼리: 차량 모델, 엔진  
응답: 차 이름, 자동차 최저 가격  

3. [/trims?](https://www.hyundai.com/kr/ko/gw/product/v1/product/trims?carCode=NX05&carAbbreviation=NX&carPurposeCode=J&carBodyCode=J&carEnginCode=D&carMissionCode=A,T&carDriveCode=D,T&carM5LoadCode=&carM5InteriorSpaceCode=&carVersionCode=)  
쿼리: 차량 모델, 엔진, 변속기, 구동 방식  
응답: 선택할 수 있는 트림들, 각 트림의 이름과 가격  

### 알게 된 것 
차량 규격(사이즈) -> carBody    
```
# 아반떼
{
  "carBodyCode": "S",
  "carBodyName": "세단",
},
# 투싼
{
  "carBodyCode": "J",
  "carBodyName": "SUV",
}
```

차량 모델 -> CarType   
```
{
  "carTypeCode": "CN12",
  "carTypeName": "더 뉴 아반떼",
},
{
  "carTypeCode": "NX05",
  "carTypeName": "투싼",
},
```


엔진 -> carEngine(carEngine 오타인듯)
```
# 아반떼
{
  "carEnginCode": "R",
  "carEnginName": "자가용 가솔린 1.6",
{
  "carEnginCode": "L",
  "carEnginName": "자가용 LPG 1.6",
}
# 투싼
{
  "carEnginCode": "D",
  "carEnginName": "디젤",
},
{
  "carEnginCode": "T",
  "carEnginName": "1.6 가솔린 터보",
}
```   

변속기 -> carMission 
**아반떼는 변속기 옵션이 안보이는데도 T가 디폴트로 설정되어있음**  
```
# 아반떼
{
  "carMissionCode": "T",
  "carMissionName": "A/T",
}
# 투싼
{
  "carMissionCode": "A,T",
  "carMissionName": "A/T",
},
{
  "carMissionCode": "D,H",
  "carMissionName": "DCT",
}
```

구동방식 -> carDrive
```
# 투싼
{
  "carDriveCode": "D,T",
  "carDriveName": "2WD",
},
{
  "carDriveCode": "A,H",
  "carDriveName": "4WD",
}
``` 

트림 -> carTrim  
```
{
  "carTrimCode": "B",
  "carTrimName": "Smart"
},
{
  "carTrimCode": "D",
  "carTrimName": "Modern",
},
{
  "carTrimCode": "C",
  "carTrimName": "Premium",
},
{
  "carTrimCode": "P",
  "carTrimName": "Inspiration"
},
``` 

차량 모델 -> CarModel 
```
  "carModelCode": 숫자 뺀 CarTypeCode + J + carBodyCode + carEnginCode + carTrimCode + carDrive 마지막 글자
```
**중간과 마지막 숫자가 들어가는데 뭔지 정말 궁금하다.**  
EX)  
NXJJ5TPH2(투싼 1.6 가솔린 터보 Inspiration 4WD DCT)   
-> NX(투싼) + J(자가용) + J(차량 규격: SUV) + 5(?) + T(엔진: 터보) + P(트림: Inspiration) + H(구동방식: 4WD) + 2(?)   
CNJS4RDT3(더 뉴 아반떼 자가용 가솔린 1.6 Modern A/T)   
-> CN(더 뉴 아반떼) + J(자가용) + S(차량 규격: 세단) + 4(?) + R(엔진: 가솔린) + D(트림: Modern) + T(구동방식: 아반떼 디폴트) + 3(?)  
내 차량 모델 이름 규칙   
-> 숫자 뺀 CarTypeCode + carBodyCode + carEnginCode + carTrimCode + carDrive 마지막 글자  

## 3. 색상과 옵션 선택 페이지
### 주요 API들(모두 GET)
1. [/car/spec-info?](https://www.hyundai.com/kr/ko/gw/product/v1/product/car/spec-info/H/NXJJ5DPA2?siteSnCode=H&saleSpecCode=A&saleModelCode=NXJJ5DPT2)   
쿼리: 차량 구성 
응답: 차량 구성 풀네임, 외장색상, 내장색상  
->쿼리 기반으로 사용 가능한 색상 조합을 전부 반환하고 있다  

2. [/exterior-color?](https://www.hyundai.com/kr/ko/gw/product/v1/product/exterior-color/NXJJ5DDT2?saleModelCode=NXJJ5DDT2&interiorColorCode=I34&siteTypeCode=H)  
쿼리: 차량 구성, 내장색상     
응답: 선택 가능한 외장색상   

3. [/interior-color?](https://www.hyundai.com/kr/ko/gw/product/v1/product/interior-color/NXJJ5DDT2?saleModelCode=NXJJ5DDT2&exteriorColorCode=B6S)  
쿼리: 차량 구성, 외장색상     
응답: 선택 가능한 내장색상   


4. [/car/color-change?](https://www.hyundai.com/kr/ko/gw/product/v1/product/car/color-change?carCode=NX05&saleModelCode=NXJJ5DPT2&beforeInteriorColorCode=I35&beforeExteriorColorCode=B6S&interiorColorCode=I34&exteriorColorCode=B6S&optionCode=)  
쿼리: 차량 모델, 차량 구성, 이전 내장색상, 이전 외장색상, 변경할 내장색상, 변경할 외장색상   
응답: 수정될 내장색상, 외장색상, 트림 정보 목록들(before, after)  

5. [/car/check/spec-code](https://www.hyundai.com/kr/ko/gw/product/v1/product/car/check/spec-code?saleModelCode=NXJJ5DPT2&interiorColorCode=I37&exteriorColorCode=TW3&carSpecCode=N)  
쿼리: 구분, 외장색상, 내장색상  
응답: 가능한 조합인지에 대한 YES, NO  

6. [/options/choice?](https://www.hyundai.com/kr/ko/gw/product/v1/product/options/choice/NXJJ5DDT2?saleModelCode=NXJJ5DDT2&saleSpecCode=A)  
쿼리: 차량 구성, 구분  
응답: 선택 가능한 상세 품목, choiceOptionGroupCodes(?????)  

7. [/options/tuix?](https://www.hyundai.com/kr/ko/gw/product/v1/product/options/tuix/NXJJ5DCT2?saleModelCode=NXJJ5DCT2&saleSpecCode=A&optionCode=EX2&exteriorColorCode=B6S&interiorColorCode=I34&carAbbreviation=NX)  
쿼리:    
응답: 선택 가능한 tuix(액세서리, 퍼포먼스)  

8. [/option-required-choice?](https://www.hyundai.com/kr/ko/gw/product/v1/product/option-required-choice?saleModelCode=NXJJ5DDT2&saleSpecCode=A&exteriorColorCode=B6S&interiorColorCode=I34)  
쿼리: 차량 구성, 구분, 외장색상, 내장색상  
응답: 좀더 알아봐야 될 듯  

9. [/tuix-required-choice?](https://www.hyundai.com/kr/ko/gw/product/v1/product/tuix-required-choice?saleModelCode=NXJJ5DDT2&optionCode=&saleSpecCode=A)  
쿼리: 차량 구성, 상세 품목, 구분  
응답: 결과물이 보이는 경우가 없음. 프로젝트 내에서는 사용 안해도 될 듯  

10. [/check/spec-code?](https://www.hyundai.com/kr/ko/gw/product/v1/product/car/check/spec-code?saleModelCode=NXJJ5DDT2&interiorColorCode=&exteriorColorCode=B6S&carSpecCode=A)  
쿼리: 차량 구성, 외장색상, 내장색상, 구분  
응답: 가능한 조합인지를 확인해주는 듯 ->  YES, NO  

11. [/disable-option?](https://www.hyundai.com/kr/ko/gw/product/v1/product/disable-option/NXJJ5DDT2?saleModelCode=NXJJ5DDT2&saleSpecCode=A&optionCode=MN1)  
쿼리: 차량 구성, 구분, 상세 품목  
응답: 선택한 옵션 때문에 선택 불가능해지는 상세 품목들을 반환 -> 업데이트 

12. [/add-possible-option?](https://www.hyundai.com/kr/ko/gw/product/v1/product/add-possible-option/CNJS4RBT3?saleModelCode=CNJS4RBT3&saleSpecCode=A&optionCode=CV1)  
[이거는 왤까... 세이지그린](https://www.hyundai.com/kr/ko/gw/product/v1/product/add-possible-option/CNJS4RDT3?saleModelCode=CNJS4RDT3&saleSpecCode=B&optionCode=SGI)  
1번째 것은 내가 생각한대로인데, 2번째 것은 이해가 잘 안된다. 무슨 목적인지 모르겠다.  
쿼리: 차량 구성, 외장색상, 내장색상, 구분  
응답: 선택한 옵션 때문에 선택 가능해지는 상세 품목들을 반환 -> 업데이트  

13. [/disable-tuix?](https://www.hyundai.com/kr/ko/gw/product/v1/product/disable-tuix/NXJJ5DCT2?saleModelCode=NXJJ5DCT2&tuixCode=NX3858)  
쿼리: 차량 구성, tuix  
응답: 비활성화되어야 하는 tuix 목록 반환  

14. [/option/del?](https://www.hyundai.com/kr/ko/gw/product/v1/product/option/del/NXJJ5DDT2?saleModelCode=NXJJ5DDT2&saleSpecCode=A&afterOption=HEC&beforOption=MN1)  
[위에랑 이거랑 좀 다른데... 좀 더 봐야 알 듯](https://www.hyundai.com/kr/ko/gw/product/v1/product/option/del/CNJS4RBT3?saleModelCode=CNJS4RBT3&saleSpecCode=A&afterOption=IFN&beforOption=)  
쿼리: 차량 구성, 구분, 변경 전 상세 품목, 변경후 상세 품목  
응답: 제거해야 되거나, 추가해야 되는 옵션 목록을 반환  

### 알게 된 것
초기에 차량 모델 ID와 구분을 통해 모든 정보를 가지고 옴.  
-> 구분이 상세품목 취급이 되므로 쿼리에 있는 구분은 필요가 없어짐.  
1. 사용할 수 있는 내장색상과 외장색상의 모든 조합이 반환됨.  
-> 예를 들어 내장색상 3개 외장색상 5개면 총 15개가 온다.  
2. 초기에 선택 가능한 상세 품목을 반환함  
-> 동시에 선택 불가능한들도 다같이 온다. 단 특정 조건에 활성화 되는 품목들은 반환 X    
3. 초기에 선택 가능한 tuix(액세서리, 퍼포먼스)가 반환됨.  
-> 상세 품목과 마찬가지다.  

아반떼에 세이지그린(내장색상)과 상세 품목(세이지그린, 150000)의 관계 때문에 특정 색상이 선택되었을 때,  
상세품목을 선택하도록 하는 추가적인 API가 필요해보임.  
EX) /choice-option-by-interior-color?interiorColorCode=~ 

## 3. 구매 페이지 

 


옵션(구분)을 spec이라고 부르는 것 같다.    
