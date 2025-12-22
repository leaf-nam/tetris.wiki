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