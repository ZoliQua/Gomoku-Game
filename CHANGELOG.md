# Changelog

All notable changes to this project are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the project uses
[Semantic Versioning](https://semver.org/).

## [2.3.4] — 2027-01-01

### Changed

- Vendored kit (`src/arcade/`) updated: the registry knows the three new arcade games, Mill, Dice poker and Missile defence,
  with their accent colours and the new Dice tag.
- README (English, German, Hungarian): the Zoltan's Arcade family table lists all twenty-four games.

## [2.3.3] — 2026-12-28

### Fixed

- Vendored kit (`src/arcade/`) updated: on phones (up to 640 px) a long stat label wraps to two lines and its column widens to
  fit it, instead of being cut off with an ellipsis; the German “best” label is “Rekord” (“Bestwert” was cut off at 375 px).
- The Streak value (“0 · best 0”) was cut off in its stat column on phones. Up to 640 px it shows the short “0 ★0” (the best
  streak smaller and dimmed); screen readers and the tooltip keep the full wording.
- German round texts and README say “Rekord” as the stat does (they still said “Bestwert”); the Hungarian README names the
  “Rekord” stat as the game does.

## [2.3.2] — 2026-12-26

### Changed

- Vendored kit (`src/arcade/`) updated: the registry knows the three new arcade games, Reversi, Mahjong solitaire and Word guess,
  with their accent colours.
- README (English, German, Hungarian): the Zoltan's Arcade family table lists all twenty-one games.

## [2.3.1] — 2026-12-19

### Changed

- Vendored kit (`src/arcade/`) updated: the registry knows the three new arcade games, Checkers (Dáma), Sudoku and Nonogram,
  with their accent colours.
- README (English, German, Hungarian): the Zoltan's Arcade family table lists all eighteen games.

## [2.3.0] — 2026-11-14

### Added

- Rules dialog with a five-in-a-row diagram (opening it pauses the round).
- Finish early: ends the round on purpose and ranks the current round score (0 while the round is in play); "Finished early" on the game-over card.
- Touch controls: tap an intersection; the board spans the full screen width so cells are at least 24 px at 360 px; the last move is marked with a ring.
- Full-screen button (CSS full-screen mode on iPhone); `viewport-fit=cover` for the notch.
- README in English, German and Hungarian; the family table lists all fifteen games, including Snapszer.

## [2.2.1] — 2026-11-14

### Changed

- Vendored kit (`src/arcade/`) updated: the registry knows the three new arcade games, Minesweeper, Solitaire and Ulti, with their accent colours.
- README: the Zoltan's Arcade family table lists all fourteen games.

## [2.2.0] — 2026-11-09

### Added

- Three languages: English, Hungarian and German, switchable in the top bar / settings and by `?lang=en|hu|de`; the choice is shared across the arcade (`arcade.lang`).
- Dental mode (off by default, shared `arcade.dental`, `?dental=1`): the stones become teeth (the former Stones ↔ Teeth toggle is now the shared mode). Presentation only: rules, scores, stats and saves are unchanged.

### Changed

- Numbers use the locale's digit grouping.
- Links now point to https://dulzoltan.hu/arcade/ (the arcade moved to its new domain).

## [2.1.2] — 2026-11-04

### Changed

- Vendored kit (`src/arcade/`) updated: the registry knows the eleventh arcade game, Texas Hold'em, with its accent colour.
- README: the Zoltan's Arcade family table lists all eleven games.

## [2.1.1] — 2026-11-01

### Changed

- Vendored kit (`src/arcade/`) updated: the registry knows the tenth arcade game, Nut Sort, with its accent colour.
- README: the Zoltan's Arcade family table lists all ten games.

## [2.1.0] — 2026-10-29

### Changed

- Vendored kit (`src/arcade/`) updated: the registry knows the three new arcade games — Breakout, Space Invaders and
  Connect Four — with their accent colours; the duel round-score docs mention Connect Four.
- README: the Zoltan's Arcade family table lists all nine games.

## [2.0.0] — 2026-10-26

### Added
- Shared Zoltan's Arcade kit (`src/arcade/`): unified stats, theme, standalone shell and UI (StatPanel, GameOverlay, KeyHelp, SaveBadge).
- Arcade scoring: every round is scored with the kit's `duelRoundScore` (difficulty = mode, moves = stones on the board, 225 cells, outcome from the human side). PvP rounds are unranked (`ranked: false`).
- Stat panel with Points (match total), Best (best single round), W–L–D (B–W–D in PvP), Streak (current · best per mode) and Time.
- `idle` start screen before the first round and **P / Esc pause** that freezes input, the AI and the timer.
- Autosave & resume of the whole match (`arcade.session.gomoku`) with a strict validator; restored paused with **Welcome back**. The match survives between rounds and is dropped only by Reset match / Discard.
- **Reset match** button (and **C**, as in Tic-Tac-Toe) with an in-board confirmation.
- `GomokuDemo` attract mode: Medium vs Medium on the real reducer, one move every 300 ms, restarts 1.5 s after a round.
- `embedded`, `onGameOver`, `onRunEnd` and `onStatusChange` props (shared `ArcadeGameProps` contract).
- Vitest + Testing Library suite (rules incl. edges/overlines/draws, AI, scoring, persist, demo, component behaviour) replacing `scripts/sanity.mjs`; `npm run check`; GitHub Actions CI.
- Code of Conduct, Contributing, Contributors and Security docs, issue/PR templates, game favicon.

### Changed
- The game opens in **Medium** (ranked) mode; PvP is still one key (1) away.
- **Esc** now pauses (arcade standard) instead of opening "reset scores"; reset moved to the Reset match button / **C**. Shift+Esc is gone.
- Icon toggle moved from **T** (now the arcade theme key) to **I**.
- **Space / Enter** also start the first round, resume and open the next round.
- UI rebuilt on the arcade design system (dark & light); board styles moved to a CSS Module, page-level `page.css` and the `.gmk-app` stylesheet removed.
- Toolchain aligned with the arcade games (ESLint 9 flat config via `typescript-eslint`, Vitest 2, jsdom); base path is relative (`base: './'`).
- Settings keys are unchanged: `gomoku.iconStyle`, `gomoku.aiSpeed`, `gomoku.soundEnabled`, `gomoku.highScore.<mode>` (best streaks).

### Fixed
- Pressing Enter / Space during the AI's thinking delay placed a stone **for the AI** (the keyboard path skipped the turn check); `place` now accepts human turns only.
- The winning-line SVG was inset 12 px inside the board grid, so the strike did not line up with the stones; its dash animation now uses `pathLength` so long diagonals are fully drawn.
- Every stone rendered the same two SVG gradient ids (up to 225 duplicate `id`s); ids are now unique per stone.
- Hotkeys fired while typing in form fields and with Cmd/Ctrl held (e.g. Cmd+R started a new round and blocked the browser reload); the keyboard listener was re-attached on every cursor move.
- **T** collided with the arcade theme toggle.
- Clicking the already selected mode wiped the match tally.
- `npm run typecheck` checked nothing (`tsc --noEmit` on the empty solution tsconfig); it now runs `tsc -b`.
- Board colours followed `prefers-color-scheme` instead of the arcade theme, and `page.css` styled `:root` / `body` globally.
- Board `role="grid"` without rows was invalid ARIA; cells are now labelled buttons in a labelled group, and segmented controls use `aria-pressed`.
- Cell click handlers were recreated on every render, defeating `Cell` memoisation.

## [1.0.0] — 2026-04-30

- First release (2026-04-29): 15 × 15 Gomoku with PvP / Easy / Medium / Hard (α-β) modes, stones ↔ teeth toggle, best streak and round timer.
- Feature pack (2026-04-30): loser-goes-first, AI speed setting, per-mode best streaks, Esc confirmation dialog and optional sound effects.
