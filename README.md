# Tetris Game

A neon-styled Tetris with hold piece, ghost piece, combo and back-to-back scoring, levels and persistent records.

**▶ Play the live demo: [linhtruong.com/game/tetris](https://linhtruong.com/game/tetris)** — no install, runs in your browser.
You can also open `Tetris.html` from this repo locally, or use this repo's GitHub Pages site once enabled.

![Gameplay](gameplay.gif)

**Controls:** Arrow keys to move/rotate, Space for hard drop — touch controls on mobile.

## The AI in this game

The Auto-AI is a feature-based placement agent (aggregate height, holes, bumpiness, line clears) with two-piece lookahead. Every game in this series ships with an **AI attract mode** (idle on the menu and the game demos itself) and a **toggleable Auto-AI** that can take over play at any time.

## Architecture

```mermaid
flowchart LR
    GEN[7-bag piece generator] --> BOARD[Board state<br/>10 × 20 grid]
    IN[Input<br/>move · rotate · hold · drop] --> BOARD
    BOARD --> LOCK[Lock & line clear<br/>combo · back-to-back scoring]
    LOCK --> REN[Render<br/>board · ghost · next · hold]
    BOARD --> EVAL[Placement evaluator<br/>height · lines · holes · bumpiness]
    EVAL --> SEARCH[Two-piece lookahead search]
    SEARCH -->|best placement| BOARD
    LOCK --> SAVE[(localStorage<br/>records)]
```

The whole game — engine, AI, graphics, sound — lives in the single file `Tetris.html`: a strict-mode IIFE with banner-sectioned modules (input, loop, entities, AI, render, audio), so the file that ships is the file you read.

## Engineering rules

- **One self-contained HTML file** — no build step, no dependencies, no frameworks. View source; that's the whole project.
- **Zero external requests** — graphics are procedural canvas, sound is synthesized WebAudio, and any fonts are embedded in the file. Disconnect the network and it still runs perfectly.
- **Deliberate dialect** — the JavaScript sticks to a widely compatible style (strict-mode IIFE, `var`, function declarations) so the exact file that ships runs on any modern or modest browser, straight off disk, with no transpile step.
- **Desktop + mobile** — keyboard/mouse and touch controls, responsive fullscreen layout.
- **Persistent records** — best scores and settings in `localStorage`.

## Testing

Headless smoke tests ship in `tests/` (Node 18+, zero dependencies):

```sh
node tests/smoke.mjs
```

They verify zero external requests, the single-file shape, a clean parse, and 30 animation frames of runtime without throwing.

## Run locally

```sh
git clone https://github.com/linhqtruong/tetris-game.git
cd tetris-game
# open index.html (redirects to the game) — or open Tetris.html directly
```

## Author

Built by [Linh Q Truong](https://github.com/linhqtruong) — Senior AI Engineer. One of eight single-file AI arcade games, all playable at [linhtruong.com/games](https://linhtruong.com/games/).

**Website: [LinhTruong.com](https://linhtruong.com)**

## License

MIT — see [LICENSE](LICENSE).
