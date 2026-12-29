# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Running

Vanilla JS + Canvas. No dependencies, `package.json`, build, linter or tests; verify changes by playing in a browser.

```bash
open index.html                # direct
python3 -m http.server 8000    # or via a local server
node --check game.js           # syntax check only
```

Keep it dependency- and build-free. README, UI text and code comments are in Spanish (HUD labels are in English).

## Architecture

`index.html` holds the DOM (board canvas, side panel, one overlay), `style.css` the dark theme, and `game.js` all the logic as top-level functions sharing module-level mutable state (`board`, `current`, `next`, `score`, `paused`, `gameOver`, ...). `init()` resets that state and is used both at startup and by the restart button.

- **Cell encoding:** `board[r][c]` and piece shape cells hold the same integer: `0` is empty, `1`-`8` is the piece type (`8` is the hollow 3×3 "tuerca", spawned with `NUT_CHANCE`), which indexes both `PIECES` and `COLORS`.
- **Movement:** every move, rotation, gravity step and the ghost piece is validated with `collide(shape, x, y)` before mutating `current`. Rows above the board (`y < 0`) are allowed. `tryRotate()` adds horizontal wall kicks.
- **Turn cycle:** `lockPiece()` → `merge()` → `clearLines()` (score, level, `dropInterval`) → `spawn()`, which calls `endGame()` if the new piece collides. It is reached from gravity in `loop()`, `softDrop()` and `hardDrop()`.
- **Loop and rendering:** `loop()` is a `requestAnimationFrame` loop that accumulates time toward `dropInterval` and redraws the board each frame. The next-piece canvas is redrawn only in `spawn()`; the HUD only when `updateHUD()` is called.
- **Overlay:** pause and game over share `#overlay`, so a change to one state's presentation affects the other.

## Coupled values

Changing `COLS`, `ROWS` or `BLOCK` also requires updating the `#board` canvas `width`/`height` in `index.html` (`COLS × BLOCK` by `ROWS × BLOCK`). The README documents the tunable constants and their defaults; update it when they change.
