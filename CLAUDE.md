# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

Vanilla JS Tetris (HTML5 Canvas). No dependencies, no `package.json`, no build, no tests, no linter. The README is in Spanish, as are the UI strings (`PAUSA`, `GAME OVER`, `Puntuación`); keep new user-facing text in Spanish.

## Running

Open `index.html` directly, or serve statically (`python -m http.server 8000`) and visit `http://localhost:8000`.

## Architecture

Three files: `index.html` (DOM + two canvases), `style.css`, and `game.js` (all logic, loaded as a classic script, no modules). `game.js` uses module-level mutable globals (`board`, `current`, `next`, `score`, `paused`, `gameOver`, `animId`, ...) declared on one line and reset in `init()`.

- **Board model**: `ROWS × COLS` matrix of `0` or a color/piece index 1–7. `COLORS` and `PIECES` are index-aligned (index 0 is `null`), so a piece's cell values double as its color index.
- **Game loop**: `requestAnimationFrame` `loop(ts)` accumulates `dropAccum` and gravity-drops when it exceeds `dropInterval`. Pause/game-over use `cancelAnimationFrame(animId)`; `togglePause` restarts the loop manually and resets `lastTime`. `init()` is also the restart handler.
- **Piece lifecycle**: `lockPiece()` → `merge()` → `clearLines()` → `spawn()`. `spawn()` promotes `next` to `current`; if it collides immediately, it calls `endGame()`.
- **Scoring/speed** live in `clearLines()` (level = `floor(lines/10)+1`, `dropInterval = max(100, 1000 - (level-1)*90)`), with drop points in `softDrop`/`hardDrop`.
- **Rotation**: `rotateCW` plus simple horizontal kicks `[0,-1,1,-2,2]` in `tryRotate` (not SRS).

## Gotchas

- Canvas pixel size is hardcoded in `index.html` (`300×600` board, `120×120` next preview) and must equal `COLS×BLOCK` by `ROWS×BLOCK` if those constants change. `drawNext` uses its own block size `NB = 30` within a 4×4 grid.
- The `keydown` handler calls `updateHUD()` after every key press, and `softDrop`/`clearLines` also call it.
