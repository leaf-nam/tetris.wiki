# 📂 디렉토리 구조

## api
- core에서 사용하고 platform에서 구현하는 인터페이스(추상 클래스) 모음

### 🔹 input_handler
- 사용자 입력을 받는 API

### 🔹 renderer
- 보드, 테트로미노, 기타 UI를 그리는 API

### 🔹 network
- 외부 통신 API

## core
- 게임로직 구현

### 🔹 engine
- 전체 게임 흐름을 관리하는 엔진

### 🔹 board
- 테트리스 판(맵)
- 충돌 판정
- 라인 삭제 로직

### 🔹 tetromino
- 테트로미노 블록 정의
- 회전 로직
- 블록 타입(I, O, T, L, J, S, Z)

### 🔹 game_rule
- 게임 전체 흐름 관리
- 게임별 로직 통합 관리

### 🔹 util
- 기타 필요한 유틸성 클래스 관리

## platform
- 각 플랫폼별 구현 코드

### 🔹 linux
- 리눅스 터미널 구현

### 🔹 window
- 윈도우 터미널 구현

### 🔹 wpf
- WPF(윈도우 UI) 구현

## 디렉터리 구조 예시
```
tetris
├── api
├── core
│   ├── include
│   │   ├── board
│   │   ├── engine
│   │   ├── game_rule
│   │   ├── tetromino
│   │   └── util
│   └── source
│       ├── board
│       ├── engine
│       ├── game_rule
│       ├── tetris
│       ├── tetromino
│       └── util
├── platform
│   ├── window
│   │   ├── include
│   │   ├── source
│   │   └── tetris
│   ├── linux
│   │   ├── include
│   │   ├── source
│   │   └── tetris
│   └── wpf
│       ├── render
│       └── wpf_dll
```