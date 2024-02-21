# Rules
## Branch Rule
### 브랜치 종류
- develop : 개발자용 서버 애플리케이션 관리 브랜치
- feature : 기능별 개발 브랜치

### 브랜치 네이밍
- [브랜치 종류]/#[이슈 번호]/(기능 이름)

## Code Convention
- indent size : 4

## Commit Convention
- `[type]: #[이슈 번호] [커밋 내용]`
### Commit Type
- feat : 새로운 기능 추가
- fix : 버그, 오류 수정
- docs : 문서 수정
- style : 코드의 변화와 관련없는 포멧, 세미콜론 수정 등
- refactor : 코드 리팩토링
- test : 테스트 코드, 리팩토링 테스트코드 등 테스트 코드 관련
- chore : 빌드 업무 수정, 패키지 매니지 설정 관련, 잔 일

## Issue Convention
- 제목 : `[Commit Type] [이슈 제목]`
- Body는 이슈 템플릿대로 작성

## Pull Request
- 제목 : `[Issue Type] [제목]`
- Body는 PR 템플릿대로 작성