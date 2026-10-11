# Architecture

## High-level system

```mermaid
flowchart TB
  subgraph gba [GBA ROM thomas_bridge.gba]
    Main[src/main.cpp]
    Bridge[bridge_system]
    Phys[physics]
    Butano[Butano engine]
    Main --> Bridge
    Main --> Phys
    Bridge --> Phys
    Main --> Butano
  end

  subgraph host [Host PC]
    Tests[tests/test_physics]
    Tests --> Phys
    Tests --> Bridge
  end

  subgraph web [Web playtest]
    Vite[Vite static site]
  end

  subgraph ci [CI/CD]
    ROM[build-rom job]
    Docker[Docker image]
    CapRover[CapRover app]
    ROM --> Docker --> CapRover
    Docker --> Vite
  end

  ROM --> gba
  gba --> web
```

## Source modules

| Path | Responsibility |
|------|----------------|
| [`include/physics.h`](https://github.com/hackmods/morris-bridge-gba/blob/main/include/physics.h) | Fixed-point distance, sqrt, lerp |
| [`src/physics.cpp`](https://github.com/hackmods/morris-bridge-gba/blob/main/src/physics.cpp) | Implementations shared by GBA and host tests |
| [`include/bridge_system.h`](https://github.com/hackmods/morris-bridge-gba/blob/main/include/bridge_system.h) | Node/strut graph, materials, truss solver, routing, train |
| [`src/bridge_system.cpp`](https://github.com/hackmods/morris-bridge-gba/blob/main/src/bridge_system.cpp) | `BridgeSystem` state machine |
| [`src/main.cpp`](https://github.com/hackmods/morris-bridge-gba/blob/main/src/main.cpp) | Input, sprites, HUD labels, game loop |
| [`graphics/`](https://github.com/hackmods/morris-bridge-gba/tree/main/graphics) | Indexed BMPs + Butano JSON metadata |
| [`tests/`](https://github.com/hackmods/morris-bridge-gba/tree/main/tests) | Host `bn::fixed` mock + integration tests |
| [`web/`](https://github.com/hackmods/morris-bridge-gba/tree/main/web) | Browser emulator UI (mGBA-WASM) |

## Game loop (GBA)

```text
bn::core::init()
loop forever:
  read keypad
  if build mode: move cursor, place/connect nodes
  if test mode:  bridge_system.update()
  sync sprite positions for nodes, struts, train, labels
  bn::core::update()
```

## Memory model

- **Nodes:** `bn::vector<Node, 16>`
- **Struts:** `bn::vector<Strut, 32>`
- **No heap:** no `new` / `delete`; optional values use `bn::optional`
- **Test snapshot:** struts copied to `_saved_struts` before simulation; `end_test()` restores them

## Coordinate system

Butano sprites use a **center-origin** screen space:

- X roughly −120 … +120
- Y roughly −80 … +80 (Y increases downward on GBA)

The canyon is seeded with anchored nodes at the left and right banks (`START_NODE`, `END_NODE`).

## Web playtest architecture

See [Web playtest](web-playtest). Summary:

- **mGBA-WASM** runs the same ROM in a `<canvas>`
- **Keyboard** via `bindKey`; disabled while command input is focused
- **Input queue** serializes `buttonPress` / `buttonUnpress` with configurable hold ms
- **nginx** (production) or **Vite dev server** must send COOP/COEP headers
