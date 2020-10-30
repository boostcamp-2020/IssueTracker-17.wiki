# 1주차 스프린트

## 목표 

### IOS
- 로그인 화면, 이슈 목록, 이슈 관리, 이슈 필터, 레이블 관리, 레이블 생성, 레이블 변경, 마일스톤 관리, 마일스톤 생성, 마일스톤 변경 View 및 기능 만들기

### Web
- Sequelize Model 개발, route, controller, Passport, OAuth, API

## API
- /user
  - https://documenter.getpostman.com/view/12313204/TVYJ5Ggp
- /issue
  - https://documenter.getpostman.com/view/12313204/TVYJ7HRZ
- /milestone
  - https://documenter.getpostman.com/view/10355851/TVYJ5GXz
- /label
  - https://documenter.getpostman.com/view/9916489/TVYJ5GcP
- /has_label
  - https://documenter.getpostman.com/view/9916489/TVYJ6xKq
- /has_assignee
  - https://documenter.getpostman.com/view/12313204/TVYJ6xUX
- /comment
  - https://documenter.getpostman.com/view/10355851/TVYJ6xQ7


> 2020.10.26 ~ 2020.10.30일 까지의 작업

## 스크럼과 회고

### 월

- 첫날이라 스크럼 없음 

### 화

- 오프라인 회의

### 수

- 어제 작업한 내용
  - 강진구 : Label Model 구현, Controller 에서 CRUD 구현 및 PostMan으로 테스트 완료
  - 유선규 : 깃허브 소셜 로그인, 로그인 관련 contorller, 인증 middleware 구현
  - 신동민 : milestone Model 생성
  - 김병인 : 소셜로그인 구현(깃허브, 애플) 및 로그인 화면 완료
  - 이상윤 : 이슈 화면 구현 중 
- 금일 작업할 내용
  - 강진구 : Issue 관련 api 협업 및 insert 구현
  - 유선규 : user관련 api 구현, issue관련 api 협업
  - 신동민 : milestone CRUD구현
  - 김병인 : 레이블, 마일스톤 구현
  - 이상윤 : 이슈, Filter, Edit화면 구성
### 목

- 어제 작업한 내용
  - 강진구 : issue insert 구현, has_label CRUD 구현
  - 유선규 : user관련 api 구현, issueDelete api 구현, issue has_assignee CRUD 구현 시작
  - 신동민 : milestone CRUD구현, issue Update restapi구현, comment CRUD구현 
  - 김병인 : 레이블 View 구현
  - 이상윤 : Navigation controller, tab bar controller 추가, 이슈 화면 table view 구현
- 금일 작업할 내용
  - 강진구 : has_label CRUD test, API Documentation 만들기, API 서버 ncloud 배포
  - 유선규 : issue has_assignee, has lable api 구현, 백엔드 캐시 알아보기
  - 신동민 : comment CRUD test 및 PR, api doc 작성
  - 김병인 : 레이블 추가/생성 모달 및 마일스톤 구현 
  - 이상윤 : 이슈 테이블 구현 마무리, filter modal page 구현

### 금

- 어제 작업한 내용
  - 강진구 : 
  - 유선규 : issue has_assignee, api doc 작업, issue model 보완
  - 신동민 : comment CRUD test 및 PR, api doc 작성, React 스터디
  - 김병인 : 레이블 추가 / 생성 모달 구현 및 마일스톤 ViewPage 구현
  - 이상윤 : 이슈 화면 전체선택, 해제 구현 및 하단 tab bar 개선중
- 금일 작업할 내용
  - 버그수정, 피어세션 및 데모

## 회고

- 이번주 긍정적인 부분
  - 강진구 : 
  - 유선규 :
  - 신동민 :
  - 김병인 :
  - 이상윤 :
- 이번주 부정적인 부분
  - 강진구 : 
  - 유선규 :
  - 신동민 :
  - 김병인 :
  - 이상윤 :
- 고민한 점
  - 강진구 : 
  - 유선규 :
  - 신동민 :
  - 김병인 :
  - 이상윤 :