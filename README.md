# classroom-games-online
Classroom games: online dual Go + Domineering, Chomp for pairs with a student worksheet, and a projector-ready Brussels Sprouts.

## Pages
- `index.html` — landing page with all games
- `games/dual-game-online.html` — two-player Go & Domineering with 4-letter room codes
- `games/chomp.html` — Chomp for pairs in breakout rooms: board opens immediately, square cookies size to the window, poison cookie bottom-left, chomp removes the cookie plus everything above and to the right, hover preview (two-tap on touch), 2×2 to 6×7, Undo, full screen.
- `worksheets/chomp-worksheet.pdf` — printable Chomp Strategy Lab (Grades 6–9): 3 student pages plus a teacher answer key page.

- `games/brussels-sprouts.html` — teacher-led Brussels Sprouts for the projector: freehand curved lines between open ends, one hash mark per line, strict no-crossing rules with a plain-English reason when a move is refused, live V/E/F counts, 1–4 starting spots, large type, Undo, full screen.

## Notes
- Single file per game, no build step, no external CDN dependencies.
- The original single-device classroom games stay in the separate `classroom-games` repo.
