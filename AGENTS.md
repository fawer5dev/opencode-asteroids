# AGENTS.md

## Run and verify

- Dependency-free static Canvas app: no package manifest, build step, automated tests, or lint/typecheck configuration. `index.html` loads `game.js` as a classic, non-module script.
- Run `npx serve .` and open `http://localhost:3000`, or open `index.html` directly in a browser.
- `node --check game.js` checks syntax only; runtime code requires the browser DOM/canvas. After gameplay changes, manually check controls, asteroid hits/splitting/scoring, death/respawn and game-over restart, and level advancement.

## Structure and invariants

- All entities and mutable game state live in `game.js`. Startup is at the bottom: `initGame()` then `requestAnimationFrame(loop)`; each frame runs `update(dt)` before `draw()`. Collision handling, scoring, and state transitions are centralized in `update()`.
- The 800×600 canvas size is duplicated in `index.html` attributes and the `W`/`H` constants in `game.js`; change both together because movement wrapping and gameplay bounds use `W`/`H`.
- `dt` is seconds and is capped at 0.05 per frame; velocities and timers use that time unit.
- Keyboard handlers use `event.code`. `pressed()` consumes edge-triggered input: Space fires once per press and also restarts after game over. Add gameplay keys to the `preventDefault` list when browser scrolling must be suppressed.
- Existing player-facing text and documentation are Spanish; preserve that language unless intentionally changing localization.
