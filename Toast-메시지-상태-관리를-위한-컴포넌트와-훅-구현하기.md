## 문제 상황
- API 호출 성공/실패 등의 상황에서 유저가 수행한 액션에 대해 일관성 있는 피드백 제공 필요

## 해결 과정
- Toast 메시지 상태 관리를 위한 Store, Toast/Toaster 컴포넌트 및 useToast hook을 직접 구현

### Toaster Store [🔗 Code Link](https://github.com/masters2023-project-team05-second-hand/second-hand-max-fe/blob/dev/fe/src/store/toaster.ts)

### Toaster, Toast Component [🔗 Code Link](https://github.com/masters2023-project-team05-second-hand/second-hand-max-fe/blob/dev/fe/src/components/common/Toaster.tsx)

### useToast Hook [🔗 Code Link](https://github.com/masters2023-project-team05-second-hand/second-hand-max-fe/blob/dev/fe/src/hooks/useToast.tsx)

## 핵심 트러블 슈팅
- 애니메이션 효과