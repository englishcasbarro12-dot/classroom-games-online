# classroom-games-online
Classroom games: online dual Go + Domineering, the Unit 2 Grundy-number games (Chomp, Cram, Nim), the impartial King Game with a game-trees lab, and a projector-ready Brussels Sprouts.

## Pages
- `index.html` — landing page with all games
- `games/dual-game-online.html` — two-player Go & Domineering with 4-letter room codes
- `games/chomp.html` — Chomp for pairs in breakout rooms: board opens immediately, square cookies size to the window, poison cookie top-left, a bite removes the cookie plus everything below it and to its right, hover preview (two-tap on touch), presets 2×2 / 2×3 / 3×3 / 3×4 / 4×4 plus custom up to 6×7 (3×3 by default), Undo, full screen.
- `games/cram.html` — Cram: place dominoes on pairs of free squares, either orientation; normal or misère play; boards 2×2, 2×3, 3×3, 3×4, 4×4 (default), 4×5, 5×5, 6×6; snap preview, move counter, Undo, Play again, full screen.
- `games/nim.html` — Nim with 1–3 heaps: take any number of counters from one heap; optional "Numbers" panel shows the binary xor and whether the position is winning; Undo, Play again, full screen.
- `worksheets/chomp-worksheet.pdf` — printable Chomp Strategy Lab (Grades 6–9): 3 student pages plus a teacher answer key page. Superseded for Unit 2 by the rebuilt workbook: its mirror-trick, strategy-stealing and rectangle-detective pages are folded into `WTWN/Unit2_Play_Discover.pdf` pages 5–6, with the poison cookie top-left to match the slide deck and the games. This sheet keeps the old bottom-left poison, so use it only for its part 1 play log or as a paper backup.

- `games/king-game.html` — the impartial King Game for two players on one screen (Zoom breakout-room friendly): a king starts top-right, moves one square left, down, or down-left; the player who moves it to the bottom-left corner wins. Boards 2×2 to 6×6 (4×4 default), legal moves marked, move counter plus a ← ↓ ↙ move trail, Undo, Reset, keyboard arrows (Shift+← is diagonal), full screen.
- `worksheets/game-trees-worksheet.pdf` — printable Game Trees Lab (Grades 6–9, CTY Game Strategy Week 1): 5 student pages plus a 2-page teacher answer key and breakout-room timing notes. Uses the deck's coordinates — (x, y), columns left to right and rows bottom to top, so (1,1) is the bottom-left corner — and the lesson-plan notation ◯ (losing) / ✓ (winning). Covers game-tree vocabulary, building and labelling the 2×3 tree, backward induction, the 3×3 outcome grid, and leaf counting (Delannoy numbers).

- `games/brussels-sprouts-data.html` — Brussels Sprouts Data Lab for pairs in breakout rooms: the same game on a roomier board (1600×1000, smaller hash marks) so a game on 2–6 crosses can be played to the end; stats add a line counter (Lines drawn / m) beside Dots (V), Edges (E), Faces (F), Open ends and V − E + F; a data table records one row per finished game (n, lines, V, E, F, open ends, V − E + F) with chips for which sizes are collected, per-row delete, _Copy for Teams_ (tab-separated clipboard) and CSV download; table saved in localStorage; _Find a move_ draws one legal line for a pair who are stuck (Undo takes it back so they can try another route). No `5n − 2` or `4n` shown anywhere — the formula stays to be discovered.
- `games/brussels-sprouts.html` — teacher-led Brussels Sprouts for the projector: board starts with 1–6 crosses (each a + with a green dot on its 4 tips), freehand curved lines from dot to dot, one new hash mark per line, strict no-crossing rules with a plain-English reason when a move is refused, live dot/edge/face counts that match the Unit 1 slides (V = 5n+3m, E = 4n+4m, F = 4n at the end), large type, Undo, Reset, full screen.

## Notes
- Single file per game, no build step, no external CDN dependencies.
- The original single-device classroom games stay in the separate `classroom-games` repo.
