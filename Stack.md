
![수정본](https://github.com/taing-project-team/taing/assets/119389600/3933c94a-c991-463c-bf2c-806eaeaadd2f)


# Front-end 기술 스택
## react 
- 프론트엔드의 꽃
- 웹 프론트엔드 개발 사이에서 대세로 자리잡은 프레임워크 (실제로 지난 1년간 가장 많이 사용한 프레임 워크)
<br> 참고: [frontend trend](https://tsh.io/state-of-frontend/)

## vite
- 모듈을 따로 설치해줘야 한다는 단점이 있지만 기존의 웹팩 보다 개발 서버 구동 속도가 100배 이상 빠름
- HMR(Hot Module Replacement) 제공해서 변경 사항만 수정해 조금 더 빠르게 번들링 해주는 장점이 있음

## typescript
- 팀 기반 개발에서 더 견고한 코드 구조와 타입 안정성을 유지하고자 선택

## recoil
- react내 useState 같은 훅(hook)만으로는 복잡한 상태관리가 어려워 따로 별도 라이브러리를 사용하기로 결정
- Redux를 비롯한 여러 상태관리 라이브러리가 있지만 react 친화적이고, redux 보다 쉬운 recoil로 선택
 
## SCSS
- CSS의 문법을 확장하여 보다 효율적이고 유지보수가 용이한 스타일 시트를 작성할 수 있다는 장점이 있어 선택


# cloud

## firebase
- 이전 프로젝트시 더미 데이터를 사용해 데이터를 불러오는 방식을 선택했지만, <br> 
리액트 프로젝트에서는 실제 개발 환경과 유사한 방식으로 방향을 잡게되어 서버리스 서비스인 firebase 를 사용하기로 함. 
- 이미지파일, 로그인 인증 기능 등의 부분에서 사용 

