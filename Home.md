Welcome to the Team-auction wiki!


마요 api 만들면서 배워볼 점


- ControllerTest 시에
데이터값 생성방법
HashMap<String, Object>로 넣기
jsonString="{}"형식으로 넣기
Dto object를 objectMapper로 변경해서 넣기

보낼때
-PARAM
-content

차이점과, 실제프론트에서  쓰는 방식과의 대응점


- RequestBody, requestparam, pathvariable 정리 , HttpMessageConverter
https://bamdule.tistory.com/131
https://yoojh9.github.io/%EC%8A%A4%ED%94%84%EB%A7%81%EB%B6%80%ED%8A%B8-HttpMessageConverter/

- errorcode사용 vs Excpetion 만드는거 

web config webMvcConfigurer의 converter 
formatter registry

@Validated , valid,  validator -> subset, class, regex

jsoninclude, jsonCreater

requestparam이 enum일때 json오류, 생기는문제들

Constraintviolation, methomatch..어쩌고 차이

cascade, onetyomany, add할때 자식에도 값넣어주는것

 transactional, modifying, query 


List로받아오는 request데이터 미리 filtering null값,빈값 
https://goodgid.github.io/Pitfalls-of-Query-String/

 @mock vs @injectmock vs @mockbean
https://blusky10.tistory.com/330