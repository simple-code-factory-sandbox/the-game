# Minesweeper game

Task: #113
Kind: implementation

## Goals

- Deliver a playable Minesweeper game as a single self-contained HTML file at the repository root: `index.html`.
- Include all markup, CSS, and JavaScript in `index.html` with no external dependencies (no external scripts, stylesheets, fonts, or images).
- Provide a fixed beginner board (9x9, 10 mines), Russian UI text, a mine counter, and a new-game/reset control, with behavior observable through the DOM and a small browser-global API for automated tests.

## Non-goals

- No difficulty selection, custom board sizes, or custom mine counts.
- No timer.
- No right-click flagging, no question-mark state, and no chord/middle-click actions.
- No "safe first click" guarantee; the first revealed cell may be a mine.
- No persistence (localStorage), no high scores, no sound, no animations required beyond basic CSS state styling.
- No server-side code, build tooling changes, or additional files.

## Behaviour and data

- Board configuration is fixed: 9 rows, 9 columns, 10 mines. Rows and columns are indexed 0-based internally (`row 0..8`, `col 0..8`).
- On page load, the game initializes a new 9x9 board with exactly 10 mines placed at random distinct cells. The game status is `playing`.
- The mine counter displays the total mine count (`10`). Because flagging is not implemented, the displayed mine counter remains `10` for the lifetime of a game (it resets to `10` on a new game).
- Left-clicking a hidden cell reveals it:
  - If the revealed cell contains a mine, the game is lost. The clicked mine is shown as the losing cell, all mine locations are revealed on the board, no further reveals change the board, and the status message shows `Вы проиграли!`.
  - If the revealed cell does not contain a mine, it shows the number of adjacent mines (1..8) when that number is greater than 0.
  - If the revealed cell does not contain a mine and has 0 adjacent mines, the cell is shown as empty and the game automatically reveals adjacent cells recursively (8-direction adjacency) until the revealed frontier consists of numbered cells and/or board edges; mines are never auto-revealed by this flood fill.
- A cell that is already revealed ignores further reveal actions.
- Win condition: when every non-mine cell (71 cells) is revealed and no mine has been revealed, the game is won, no further reveals change the board, and the status message shows `Вы победили!`.
- The "Новая игра" control starts a fresh game at any time (including mid-game and after win/loss): a new random placement of exactly 10 mines is created, all cells return to hidden, status returns to playing, status message returns to `В игре`, and the mine counter shows `10`.
- Right-click (context menu) on board cells has no flagging behavior. The implementation must not add flag toggling; it may optionally suppress the browser context menu on cells, but this is not required by acceptance criteria.
- All user-visible UI text is Russian. Minimum required strings: title/heading `Сапер`, button `Новая игра`, mine counter label/context showing `10`, in-progress status `В игре`, win status `Вы победили!`, loss status `Вы проиграли!`.

## Public interfaces

- File: `index.html` (repository root). A single HTML document containing inline `<style>` and inline `<script>`; no external asset references.

### Required DOM elements (stable IDs / attributes)

- `#game-title` — element whose visible text is `Сапер`.
- `#mine-counter` — element whose visible text includes the number `10` when a game is initialized/reset (and remains `10` during play because flagging is not implemented).
- `#new-game-button` — clickable control with visible text `Новая игра`; activating it starts a new game.
- `#status-message` — element showing the current game status text. Exact values:
  - `В игре` while a game is in progress (including immediately after load/reset).
  - `Вы победили!` when the player has won.
  - `Вы проиграли!` when the player has lost.
- `#board` — container for the 9x9 grid.
- Cell elements: 81 elements inside `#board`, one per board cell, each having:
  - `data-row` attribute with value `"0"`..`"8"`.
  - `data-col` attribute with value `"0"`..`"8"`.
  - `class` including the token `cell`.
  - `data-revealed` attribute: `"false"` when hidden, `"true"` when revealed.
  - When revealed and not a mine, the element's visible text is the adjacent mine count `"1"`..`"8"`, or empty text for a zero-adjacent cell.
  - When a mine is revealed (loss state), the mine cell(s) are identifiable by `data-mine="true"` and contain the visible mine marker text `💣` (U+1F4A3). Hidden cells never expose mine locations via DOM attributes.

### Required browser-global JavaScript API

The inline script must define `window.minesweeper` as an object with these methods (usable by tests after the document loads):

- `newGame(): void`
  - Starts a fresh game with a new random placement of exactly 10 mines. Resets DOM to the initial playing state.
- `reveal(row: number, col: number): void`
  - Acts as a left-click reveal for the cell at zero-based `row`, `col`. If coordinates are out of range, or the game is not in `playing` status, or the cell is already revealed, the call is a no-op (no throw).
  - Applies the same rules as a user click (mine loss, number reveal, flood fill, win detection).
- `getState(): object`
  - Returns a plain JavaScript object snapshot (not a live internal reference) with this shape:
    - `rows`: `9`
    - `cols`: `9`
    - `mines`: `10`
    - `status`: `"playing" | "won" | "lost"`
    - `revealedCount`: number of revealed non-mine cells (integer 0..71)
    - `board`: 9x9 array (array of 9 row arrays) where each cell object is `{ mine: boolean, revealed: boolean, adjacentMines: number }`. `adjacentMines` is the count 0..8 for any cell (meaningful for non-mine cells; for mine cells it may be 0 or the computed count, but tests must not depend on mine-cell adjacentMines). Indexing is `board[row][col]`.

Errors: none of these methods throw for valid numeric inputs; invalid/out-of-range `reveal` arguments are ignored as specified.

## Assumptions

- "Счетчик мин" is implemented as a mine-count display showing the fixed total `10`; because no flagging exists, it does not decrement. The exact element is `#mine-counter` and its text content contains `10`.
- The status message `В игре` is shown on initial load and after reset; this satisfies "Russian UI" and gives tests an observable playing state.
- Random mine placement uses `Math.random()` (or equivalent) and is not seeded; tests that need deterministic scenarios use `getState()` to locate mines and/or operate on a fresh board by inspecting state after `newGame()`.
- `getState().board` is a snapshot (mutating it does not affect the game).
- Cell coordinates are zero-based in `data-row`/`data-col` and in the JS API, matching array indexing.
- The board is rendered as a CSS grid (or equivalent layout) sized to 9 columns; visual styling is not pixel-specified, but cells must be visibly distinguishable as hidden/revealed.
- Revealing a mine reveals all mine locations on the board (standard Minesweeper behavior) so the player can see the outcome; this is consistent with "игра проиграна" feedback. Only the loss-triggering click is required to cause this reveal.
- Keyboard accessibility is not required beyond native button/click behavior of the chosen elements.

## Module plan

- `index.html` — the only file created/changed.
  - `<!doctype html>` document with `<html lang="ru">`.
  - `<head>`: `<meta charset="utf-8">`, viewport meta, `<title>Сапер</title>`, and an inline `<style>` block containing all styles.
  - `<body>`: heading (`#game-title`), controls area containing mine counter (`#mine-counter`) and reset button (`#new-game-button`), status area (`#status-message`), board container (`#board`), and an inline `<script>` block containing all game logic.
  - Script responsibilities: board model generation (random 10 mines), adjacent-mine counting, render/update DOM, flood-fill reveal, win/loss detection, event delegation/handlers for cell clicks and reset button, and exposure of `window.minesweeper` API.

## Acceptance criteria

- **AC-1.** `index.html` exists at the repository root and is a self-contained HTML document: it contains inline `<style>` and inline `<script>` and does not reference external `.css`, `.js`, image, or font URLs.
- **AC-2.** On load, the page shows `#game-title` with text `Сапер`, a `#new-game-button` with text `Новая игра`, a `#mine-counter` whose text contains `10`, a `#status-message` with text `В игре`, and a `#board` containing exactly 81 elements with class `cell` covering all `data-row`/`data-col` combinations for 0..8 x 0..8.
- **AC-3.** After load, `window.minesweeper.getState()` returns an object with `rows===9`, `cols===9`, `mines===10`, `status==="playing"`, `revealedCount===0`, and a 9x9 `board` where exactly 10 cells have `mine===true` and all cells have `revealed===false`.
- **AC-4.** Calling `window.minesweeper.reveal(r, c)` on a hidden non-mine cell with `adjacentMines > 0` (identified via `getState()`) sets that cell's state to revealed, leaves `status==="playing"` (unless this was the last non-mine cell), increments `revealedCount` by 1, and updates the corresponding DOM cell to `data-revealed="true"` with visible text equal to that adjacent-mine count.
- **AC-5.** Calling `window.minesweeper.reveal(r, c)` on a hidden non-mine cell with `adjacentMines === 0` reveals that cell and recursively reveals its connected zero-adjacent region and bordering numbered cells (8-direction adjacency); no mine cell becomes revealed; the DOM reflects all revealed cells with `data-revealed="true"`.
- **AC-6.** Calling `window.minesweeper.reveal(r, c)` on a hidden mine cell sets `status` to `"lost"`, makes `#status-message` show `Вы проиграли!`, reveals mine locations on the board (`data-mine="true"` on mine cells, including the clicked one, with visible text `💣`), and subsequent `reveal(...)` calls do not alter `getState()` board/status.
- **AC-7.** When all 71 non-mine cells are revealed and no mine was revealed, `status` becomes `"won"`, `#status-message` shows `Вы победили!`, and further `reveal(...)` calls do not alter the won state.
- **AC-8.** Activating `#new-game-button` (or calling `window.minesweeper.newGame()`) after a win, loss, or mid-game resets to a playing state: `#status-message` is `В игре`, `#mine-counter` text contains `10`, all 81 DOM cells have `data-revealed="false"`, and `getState()` reports `status==="playing"`, `revealedCount===0`, `mines===10`, and exactly 10 mines placed.
- **AC-9.** Revealing an already-revealed cell, calling `reveal` with out-of-range coordinates, or calling `reveal` after the game is won/lost is a no-op (no throw, no state change).
- **AC-10.** The game uses no right-click flagging behavior: no DOM cell gains a flag marker as part of required functionality, and the mine counter remains `10` throughout play.

## Risks

- Random mine placement makes some end-to-end scenarios nondeterministic if tests only click blindly; the `window.minesweeper.getState()`/`reveal(row,col)` API is provided so tests can deterministically locate mines and safe cells.
- Flood-fill recursion depth is safe for a 9x9 board but implementations should still handle the full-board expansion case; the 9x9 fixed size bounds this risk.
- If tests run in jsdom, they depend on standard DOM APIs and `click` events; the plan avoids requiring Canvas or unavailable browser APIs.
- The "mine counter remains 10" assumption follows from "no right-click flagging"; if a future change adds flags, this contract must be revisited.
- Exposing mine locations through `getState()` is intentional for testability; the DOM must not expose mine locations for hidden cells.
