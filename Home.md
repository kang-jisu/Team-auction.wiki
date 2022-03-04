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


---
구현해보고 싶은 기능 (일단 .. )

## 경기 등록 서비스

경기 일정 등록 프로젝트
- 1. 로그인 기능 구현
  - 1. 네이버로그인으  로 회원가입한다  
    - 1. 회원가입 후 자신의 롤 아이디를 입력하여 연동한다 . 중복체크  
    - 2. 만약 이상한사람이 이상한 아이디를 체크했을 경우 뭔가 처리해준다.  
    - 3. 회원정보는 네이버아이디/이름/소환사명  
  - 2. 마이페이지  
    - 1. 소환사명과 연동  
    - 2. 인증받은 회원 체킹  
  - 3. admin / user 분리  
  - 4. 회원 관리 기능  
    - 1. 이상한 회원 삭제  
    - 2. 회원 등급 수정  
    - 3. 소환사명 변경  
- 2. 경기 일정 등록  
  - 1. 리그 생성  
    - 1. 리그가 열리면 리그를 생성한다  
    - 2. 리그는 리그 종류, 기수, 리그 이름, 날짜,  
  - 2. 경기 등록 ,수정,삭제  
    - 1. 날짜  
    - 2. 참가자  
    - 3. 우선순위또는 경기 레벨  
  - 3. 리그 별 경기 조회  
    - 1. 경기와 게임id 매칭시켜 결과 저장후 연동  
  - 4. 리그 목록 조회,수정,삭제  
- 3. 회원에 따른 팀 생성  
  - 1. 한명의 회원은 하나의 리그당 한 팀에만 소속될 수 있다  
  - 2. 한명의 회원은 여러 팀을 가질 수 있다  
  - 3. 팀을 생성한 후 팀 멤버 수정을 통해 회원을 추가할 수 있다  
  - 4. 팀이 삭제되면 회원에 등록된 팀 정보가 사라진다. 회원은 삭제되지 않는다  
