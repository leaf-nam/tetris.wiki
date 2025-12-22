# 📂 디렉토리 구조
## 🔹 core
- 게임 전체 흐름 관리
- 게임 상태(진행, 종료, 일시정지)
- 타이머, 프레임 관리

## 🔹 board

- 테트리스 판(맵)
- 충돌 판정
- 라인 삭제 로직

## 🔹 block

- 테트로미노 블록 정의
- 회전 로직
- 블록 타입(I, O, T, L, J, S, Z)

## 🔹 input

- 키보드 입력 처리
- 키 매핑

## 🔹 render

- 콘솔 / SDL / SFML 렌더링 분리
- 화면 출력 책임만 담당

## 🔹 system

- 설정값
- 로그
- 플랫폼 의존 코드

## 🔹 util
- 랜덤
- 공용 헬퍼 함수

## 디렉터리 구조 예시
```
tetris/
├─ CMakeLists.txt
├─ README.md
├─ docs/
│  ├─ convention.md
│  ├─ architecture.md
│  └─ game-rules.md
│
├─ assets/
│  ├─ sounds/
│  │  ├─ move.wav
│  │  ├─ rotate.wav
│  │  └─ clear.wav
│  └─ data/
│     └─ ranking.dat
│
├─ include/
│  └─ tetris/
│     ├─ core/
│     │  ├─ game.h
│     │  ├─ game_state.h
│     │  └─ timer.h
│     │
│     ├─ board/
│     │  ├─ board.h
│     │  └─ cell.h
│     │
│     ├─ block/
│     │  ├─ block.h
│     │  └─ block_type.h
│     │
│     ├─ input/
│     │  └─ input_handler.h
│     │
│     ├─ render/
│     │  └─ renderer.h
│     │
│     ├─ system/
│     │  ├─ config.h
│     │  └─ logger.h
│     │
│     └─ util/
│        └─ random.h
│
├─ src/
│  ├─ main.cpp
│  │
│  ├─ core/
│  │  ├─ game.cpp
│  │  ├─ game_state.cpp
│  │  └─ timer.cpp
│  │
│  ├─ board/
│  │  ├─ board.cpp
│  │  └─ cell.cpp
│  │
│  ├─ block/
│  │  ├─ block.cpp
│  │  └─ block_type.cpp
│  │
│  ├─ input/
│  │  └─ input_handler.cpp
│  │
│  ├─ render/
│  │  └─ renderer.cpp
│  │
│  ├─ system/
│  │  ├─ config.cpp
│  │  └─ logger.cpp
│  │
│  └─ util/
│     └─ random.cpp
│
├─ tests/
│  ├─ board_test.cpp
│  ├─ block_test.cpp
│  └─ game_test.cpp
│
└─ build/
```