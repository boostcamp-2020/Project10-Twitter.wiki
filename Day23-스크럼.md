## 어제 한 일
- fe
  - 쿠키 설정 `getJWTFromBrowser` 함수를 활용하여 변경
  - apolloClient 선언 부 `const apolloClient = initializeApollo();` 수정
  - lazyQuery 설정
  - 트윗 추가시 업데이트 되는 로직 수정
  - follow 페이지 서버사이드 랜더링 구현
  - 로딩서클 컴포넌트 추가 
  - 글 상세 페이지 로직 수정 ( 하트, 리트윗, 댓글 )
  - 캐시 merge시 배열에 중복으로 추가되는 부분 처리
  - 커스텀 훅 사용해서 리팩토링
  - 중복된 부분 함수화 리팩토링
  - gql 파일들 ts로 수정
- be
  - 알림 트윗 정보 받아오기 ( child_tweet_number, retweet_number, heart_number )
## 오늘 할 일

- FE
  - 버그 수정 및 리팩토링
  - 서버 사이드렌더링이 Auth Provider 보다 먼저 동작해서 로그인 안되있을 때 에러 수정
  - 로컬 로그인 한번 했을떄 안되는 현상 수정 
  - 리트윗시 댓글 갯수가 0개로 변경되는 버그 수정
- 발표 ppt 만들고 발표 시나리오 짜기
- 배포
- 무료 도메인으로 잇기