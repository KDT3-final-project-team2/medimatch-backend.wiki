# 파이널프로젝트 2팀 백엔드 GitHub 규칙
1. git flow 따라서 진행 (feature/function1 처럼 브랜치 생성해서 개발)
2. Issues 작성 필수 (issue 번호 commit 앞에 달기)
3. 💥push전 rebase 필수!!!
    * [Rebase 하는 방법](https://github.com/KDT3-final-project-team2/backend/wiki/Rebase-%EC%82%AC%EC%9A%A9%ED%95%98%EA%B8%B0---%EC%9D%B8%ED%85%94%EB%A6%AC%EC%A0%9C%EC%9D%B4-%EB%B2%84%EC%A0%84)
4. PR 작성후 slack에 확인 요청
5. 누군가 확인 후 리뷰가 달리면 수정 및 본인이 merge 하기
# 그 외 규칙
* entity는 언제든지 수정 가능하나 반드시 수정이 있겠다고 알림 필수
* 그리고 수정 후 따로 commit msg에 entity 수정이라고 별도로 작성할 것
* application-local.properties 작성해서 사용할 것 (local DB 연결해서 사용하기)
    * [사용 방법](https://github.com/KDT3-final-project-team2/backend/wiki/application-local.properties-%EC%82%AC%EC%9A%A9%ED%95%98%EA%B8%B0)
* Response DTO에 결과값 감싸서 출력하기
    * [global dto](https://github.com/KDT3-final-project-team2/backend/wiki/Global-DTO)
# tip
[fork후 브랜치 생성 방법](https://github.com/KDT3-final-project-team2/backend/wiki/fork%ED%9B%84-%EB%B8%8C%EB%9E%9C%EC%B9%98%EC%83%9D%EC%84%B1%EA%B7%9C%EC%B9%99) <br>
[redis 사용법과 명령어](https://github.com/KDT3-final-project-team2/backend/wiki/Redis-%EC%82%AC%EC%9A%A9%EB%B2%95%EA%B3%BC-%EB%AA%85%EB%A0%B9%EC%96%B4)
