# 기술 스택 및 선정 이유
## 번들러: Vite & TypeScript
- Vite:
- TypeScript로 타입을 검사하여 사전에 오류를 방지할 수 있어 코드의 안정성과 개발 생산성을 높일 수 있습니다.
### CSS: Styled-Component
### 테스트 프레임워크: Jest, react-testing-library
### 라우터: react-router
### 상태 관리 라이브러리
- react query, jotai, zustand 비교: 각 라이브러리는 어떤 문제를 해결하기 위해 등장한건지?
- 우리 프로젝트에 도입해볼 부분이 있는지?
### 사용한 React API
- 프로필 이미지, nickname, login 상태, 유저가 현재 선택한 동네, 유저의 동네 목록 등 App 전역에서 공유해야 할 상태는 ContextAPI로 관리할 예정
- 새로운 상품 등록, 동네 설정 모달에서도 유저가 선택한 동네 정보를 공유하기 위해 ContextAPI를 사용 고민