# 분석
# 모든 쿼리는 테이블의 ID임
# 구분은 상세품목 취급해야되서 아래 되로 하면 안됨
# 차량 구성 id는 그냥 파라미터로 빼도 될 듯
# 2.8, 2.11, 2.12, 2.13, 2.14 API 더 알아봐야됨 


## 1. 차량 구성 선택 페이지

## 2. 색상과 옵션 선택 페이지
### 주요 API들(모두 GET)
1. [/car/spec-info?](https://www.hyundai.com/kr/ko/gw/product/v1/product/car/spec-info/H/NXJJ5DPT2?siteSnCode=H&saleSpecCode=N&saleModelCode=NXJJ5DPT2)   
쿼리: 차량 구성, 구분 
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
응답: 선택 가능한 상세 품목  

7. [/options/tuix?](https://www.hyundai.com/kr/ko/gw/product/v1/product/options/tuix/NXJJ5DDT2?saleModelCode=NXJJ5DDT2&saleSpecCode=A&optionCode=&exteriorColorCode=B6S&interiorColorCode=I34&carAbbreviation=NX)  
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
응답: 비활성화해야 하는 상세 품목을 반환 -> 업데이트 

12. [/add-possible-option?](https://www.hyundai.com/kr/ko/gw/product/v1/product/add-possible-option/NXJJ5DDT2?saleModelCode=NXJJ5DDT2&saleSpecCode=A&optionCode=MN1)  
쿼리: 차량 구성, 외장색상, 내장색상, 구분  
응답: 활성화해야 하는 상세 품목을 반환 -> 업데이트  

13. [/disable-tuix?](https://www.hyundai.com/kr/ko/gw/product/v1/product/disable-tuix/NXJJ5DCT2?saleModelCode=NXJJ5DCT2&tuixCode=NX3858)  
쿼리: 차량 구성, tuix  
응답: 비활성화되어야 하는 tuix 목록 반환  

14. [/option/del?](https://www.hyundai.com/kr/ko/gw/product/v1/product/option/del/NXJJ5DDT2?saleModelCode=NXJJ5DDT2&saleSpecCode=A&afterOption=HEC&beforOption=MN1)  
쿼리: 차량 구성, 구분, 변경 전 상세 품목, 변경후 상세 품목  
응답: 제거해야 되거나, 추가해야 되는 옵션 목록을 반환  

## 3. 구매 페이지



# 알게 된 것
## 페이지 초기화
초기에 차량 모델 ID와 구분을 통해 모든 정보를 가지고 옴.  
-> 구분이 상세품목 취급이 되므로 쿼리에 있는 구분은 필요가 없어짐.  
1. 사용할 수 있는 내장색상과 외장색상의 모든 조합이 반환됨.  
-> 예를 들어 내장색상 3개 외장색상 5개면 총 15개가 온다.  
2. 초기에 선택 가능한 상세 품목을 반환함  
-> 동시에 선택 불가능한들도 다같이 온다. 단 특정 조건에 활성화 되는 품목들은 반환 X    
3. 초기에 선택 가능한 tuix(액세서리, 퍼포먼스)가 반환됨.  
-> 상세 품목과 마찬가지다.  
 


옵션(구분)을 spec이라고 부르는 것 같다.    
