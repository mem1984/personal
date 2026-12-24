# Novice rank · review notes

[Open the rank JSON](novice-rank-draft-v1.json) · [Try the offline preview](novice-preview.html) · [Inspect puzzle provenance](puzzle-provenance.json)

**One inactive rank, 15 required units, 50 lessons.** Each division has three checkpoints. Each checkpoint pools ten distinct questions from its unit, so eight correct answers meet the documented 80% threshold. The lessons total 281 estimated minutes, excluding checkpoints and the separate graduation exam.

## Sequence

The pilot’s five unit slugs and 16 lesson slugs remain in their original divisions. The revised path adds ten units and 34 lessons. Each unit after the first names the previous unit as its prerequisite. The preview leaves everything open for review.

| Division | Required units in order | Lessons | Board tasks | Minutes |
|---|---|---:|---:|---:|
| Division V | [Read a square, trace a line](novice-preview.html#novice-v-read-the-board-squares) → [Set up and take turns](novice-preview.html#novice-v-corners) → [Make a path for a piece](novice-preview.html#novice-v-friendly-block) | 9 | 14 | 45 |
| Division IV | [Move each piece](novice-preview.html#novice-iv-knight-jumps) → [Read the pawn traffic](novice-preview.html#novice-iv-double-step) → [Before you take](novice-preview.html#novice-iv-count-trade) | 10 | 17 | 54 |
| Division III | [Check and legal replies](novice-preview.html#novice-iii-give-check) → [Keep your king safe](novice-preview.html#novice-iii-shield) → [Read a short game record](novice-preview.html#novice-iii-piece-letters) | 11 | 17 | 60 |
| Division II | [Castling, en passant and promotion](novice-preview.html#novice-ii-castling) → [A plan for the opening](novice-preview.html#novice-ii-centre) → [Bring a pawn home](novice-preview.html#novice-ii-king-helper) | 10 | 16 | 60 |
| Division I | [Finish with checkmate](novice-preview.html#novice-i-rook-mate) → [Look for one more reply](novice-preview.html#novice-i-flight) → [Read, defend and finish a short game](novice-preview.html#novice-i-trace-start) | 10 | 16 | 62 |

## Where to focus the review

- [Knight movement](novice-preview.html#novice-iv-knight-jumps) corrects the b1–c3 hint to one file and two ranks. [Look behind the checker](novice-preview.html#novice-iii-guarded-check) asks whether the square is safe after removing a checking piece.
- [Castling](novice-preview.html#novice-ii-castle-route) distinguishes an attacked rook route from an attacked king route. [En passant](novice-preview.html#novice-ii-en-passant) shows the double step, the immediate capture, the chance expiring and the opposite colour’s version.
- [Promotion](novice-preview.html#novice-ii-promote) grades the approach to rank 7. The examples use explicit queen and knight promotion suffixes, and the questions assess the choice. A v1 destination alone cannot identify the selected piece.
- [Mate or stalemate](novice-preview.html#novice-i-avoid-stalemate) replays both choices from the same board. [The final unit](novice-preview.html#novice-i-trace-start) compares an opening mistake with a defence, then tests the idea with colours reversed. The illustrated replies are examples unless the position forces a move.

## Validation of this file

| Check | Result |
|---|---|
| Whole v1 bundle | Passed the supplied curriculum-import-v1.schema.json under Draft 2020-12 using jsonschema 4.26.0. One Novice rank at index 0. Division indexes 4, 3, 2, 1, 0. |
| Structure | All 65 unit and lesson slugs unique. Prerequisites resolve earlier in the bundle. All unit and lesson publication flags and the rank activation switch are false. |
| Board legality | The chess 2.0.0 library checked every FEN and all 84 accepted moves across 80 challenges, including three castling moves and both en passant captures. White moves first in 48 tasks and Black in 32. |
| Worked examples | Replayed 151 annotated moves in 67 lines. Verified ten checkmate endings, two stalemates and five endings with insufficient material. Checked 30 illustrations. |
| Questions | 150 distinct prompts. Every question has three options, a valid answer index and feedback. Each zero-based index is correct 50 times. |
| Source evidence | Matched ten distinct puzzles to the supplied, checksum-verified export parts. Each source solution matches the start of its stored Stockfish line with zero reported first-move loss. All 76 moves in those lines replayed legally. All 63 puzzle location pointers resolve. The other 40 lessons use pilot or authored positions. |
| Offline preview | Local JavaScript tests with simulated page elements exercised all accepted moves, retries, examples, questions, lesson navigation and the 7/10 versus 8/10 scoring boundary. Browser rendering and the platform UI were not tested. |

**Platform status.** The Django backend and live database were unavailable in the supplied workspace. The review’s successful importer dry run covers the five-unit pilot only. This expanded rank still needs the platform’s dry run and editorial review, including both castling directions and the display of en passant and promotion. Nothing was applied, published or activated. Only the rank JSON is a curriculum import file.
