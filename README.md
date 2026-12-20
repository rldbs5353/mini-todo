# 나의 작은 할 일 (mini-todo) — 빌드 결과 배포본

React와 Firebase로 만든 할 일 앱을 빌드한 결과(`index.html`, `assets/`)를 올려 GitHub Pages로 공개한 저장소입니다. (2026.10, 웹서비스설계 7주차 실습)

- 공개 주소: <https://rldbs5353.github.io/mini-todo/>
- 소스 코드와 Actions 자동 배포 버전: <https://github.com/rldbs5353/mini-todo-2>

## 기능 (소스 기준)

- Firebase Authentication 이메일/비밀번호 로그인 · 로그아웃
- 로그인한 사용자별 할 일 추가 · 완료 표시 · 삭제 (Cloud Firestore)
- Firestore 보안 규칙으로 본인 할 일만 읽고 쓰기

## 배포 메모

- Pages는 main 브랜치의 파일을 `/mini-todo/` 아래에 공개합니다.
- 처음에는 `index.html`이 `/assets/...`(사이트 맨 위 경로)를 불러와 빈 화면이 떴습니다. `./assets/...` 상대 경로로 고쳐 해결했습니다.
- Firebase 웹 설정값은 빌드 파일 안에 들어 있습니다. 이 값은 브라우저에 공개되는 값이며, 데이터 접근은 Firestore 보안 규칙으로 막습니다.
