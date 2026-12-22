# 최정무

웹과 AI 서비스를 만드는 개발자입니다. 문서를 읽고 답하는 AI가 어디서 틀리는지 찾아 고치고, 그 결과를 사람이 확인하는 화면까지 만듭니다.

[이력서](https://choijungmua.github.io/resume/) · [chlwjd022@gmail.com](mailto:chlwjd022@gmail.com)

## 프로젝트

### [GGPLI](https://ggpli.com) · [소스](https://github.com/choijungmua/03_game)

여러 사람이 한 로비에서 움직이고 대화하는 웹 게임입니다. Next.js와 NestJS, Redis, WebSocket으로 만들었습니다.

로컬에서 봇 500명을 모은 시험 결과입니다. 전송량을 줄인 대신 이동 지연은 늘었습니다.

| | 전 | 후 |
| --- | --- | --- |
| 서버 송신량 | 50MB/초 | 15MB/초 |
| CPU 사용률(한 코어) | 98% | 43% |
| 이동 지연 p95 | 47ms | 70ms |

측정 방법과 설계는 [로비 실시간 동기화 문서](https://github.com/choijungmua/03_game/blob/main/docs/LOBBY-REALTIME.md)에 있습니다.

### PLAYLINK

팀에서 만든 스포츠 매칭 앱입니다. React Native와 Expo로 프로필과 위치, 매칭 화면을 맡았고, 앱 테스터를 관리하는 [Next.js 화면](https://github.com/choijungmua/playlink-tester)을 만들었습니다.

### ClickPick

장소를 찾고 공유하는 지도 커뮤니티의 [프론트엔드](https://github.com/ClickPickProject/FrontEnd)입니다.

## 쓰는 기술

TypeScript, React, Next.js, React Native, NestJS, Python, FastAPI, PostgreSQL, Redis, Docker, Vitest, Playwright
