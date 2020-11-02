## Ground Rule
- 10시 데일리 스크럼
- branch
    - Dev
        - Feature(기능별로)
    - release
- 폴더
    - IOS / Back-End / Front-End
- 분야별 회의
    - Zoom, Discord 로 진행
- 코드리뷰
    - PR 올릴때 각 파트별로 코드 확인하고 머지
## branch strategy

- master
- develop
- feature/web/name
- feature/ios/name 
- release (배포 전 develop을 merge)
- HOTFIX/name

- flow
    - feature/name 브랜치로 작업 -> feature/name으로 push
    - push한 feature/name에서 develop으로 PR, 리뷰 후 merge
    - 목 19:00 dev -> release
    - release 이후 버그픽스는 HOTFIX/name -> release로 merge

## PULL_REQUEST_TEMPLATE
> Feature/web/한줄요약  
> Feature/ios/한줄요약

### related issue

- #1
- #2

### content

내용 어쩌구 저쩌구
왜 이 작업을 이렇게 했는지에 대한 설명

## Coding Convention
- Commit types
    - feature : 새로운 기능 추가
    - fix : 버그 수정
    - docs : 문서 수정
    - style : 코드 포맷팅, 세미콜론 누락, 코드 변경이 없는 경우
    - refactor : 코드 리펙토링
    - test : 테스트 코드, 리펙토링 테스트 코드 추가


## 폴더구조

- .github/
- frontend/
- backend/
- ios/
- README.md
