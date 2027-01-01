# Validation and handoff

**Review status**  Both draft rank files pass the supplied v1 JSON Schema and two independent chess libraries. Django importer validation remains open. Neither draft has been applied. The published Novice export is still active as supplied. The files here have no effect on the live path.

[Novice v2](novice-complete-draft-v2.json) · [Beginner v1](beginner-complete-draft-v1.json) · [Blueprint](curriculum-blueprint.md) · [Published-course audit](novice-draft-audit.md) · [Provenance](puzzle-provenance.json) · [Library audit](stockfish-data-summary.md)

## Inventory

“Prior” and “new” use units / lessons. All units are required. The drafts contain 32 units, 101 lessons, 165 challenges and 320 questions. The time budget totals 620 lesson minutes, before checkpoints and exams.

| Rank | Division | Prior | New | Units | Lessons | Challenges | Questions | Minutes |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Novice | V | 3 / 9 | 0 / 0 | 3 | 9 | 15 | 30 | 45 |
| Novice | IV | 3 / 10 | 0 / 0 | 3 | 10 | 17 | 30 | 54 |
| Novice | III | 3 / 11 | 1 / 3 | 4 | 14 | 22 | 40 | 81 |
| Novice | II | 3 / 10 | 0 / 0 | 3 | 10 | 16 | 30 | 60 |
| Novice | I | 3 / 10 | 1 / 3 | 4 | 13 | 21 | 40 | 84 |
| Novice | Total | 15 / 50 | 2 / 6 | 17 | 56 | 91 | 170 | 324 |
| Beginner | V | 0 / 0 | 3 / 9 | 3 | 9 | 13 | 30 | 57 |
| Beginner | IV | 0 / 0 | 3 / 9 | 3 | 9 | 13 | 30 | 61 |
| Beginner | III | 0 / 0 | 3 / 9 | 3 | 9 | 16 | 30 | 54 |
| Beginner | II | 0 / 0 | 3 / 9 | 3 | 9 | 14 | 30 | 58 |
| Beginner | I | 0 / 0 | 3 / 9 | 3 | 9 | 18 | 30 | 66 |
| Beginner | Total | 0 / 0 | 15 / 45 | 15 | 45 | 74 | 150 | 296 |

## Import contract

| Check | Result |
| --- | --- |
| Schema | Passed both complete files against the unmodified `curriculum-import-v1.schema.json` with jsonschema 4.26.0 and Draft 2020-12. The schema itself passed its meta-schema check. |
| Root and coverage | Each file has version 1 and exactly one rank. Novice is index 0 and Beginner index 1. Both have V, IV, III, II, I at indexes 4, 3, 2, 1, 0. Each division has 3 or 4 required units and each unit has 3–5 lessons. |
| Protection of published content | All 15 published units and 50 published lessons keep their true flags. Literal export structure was incompatible with v1 in 51 places. The lesson sequence and relocated illustration challenge round-trip to the exact exported object. See the separate audit for the field mapping. |
| New status | All 17 new units and 51 new lessons are unpublished. Both `division_path_active` values are false. There was no database import or source write. |
| Slugs and prerequisites | 133 distinct unit and lesson slugs across the two ranks. All pass the 50-character limit and lowercase slug pattern. All prerequisite references resolve to earlier units in the same file. No forward references, missing links, duplicate prerequisites or cycles. |
| Teaching structure | Every lesson includes an objective or introductory focus, instruction, a guided board action with retry and success feedback, an annotated example and explained questions. Every new lesson is mapped to a unit objective. Ten questions per unit give an exact 8/10 checkpoint threshold. |
| Assessment | Reviewed the keyed answers and explanations. All 320 question prompts are distinct after trimming and case folding. Each has distinct options and a valid zero-based answer key. Correct positions 0, 1 and 2 occur 107, 107 and 106 times respectively. Published wording concerns are listed separately. |

## Chess checks

Python-chess (chess 2.0.0) checked six-field FENs, both kings, position validity, active colour, source occupancy and the legality of each destination. It replayed annotated moves in order and identified checks, checkmates, stalemates, castling, en passant and promotions. An independent pass using chess.js 1.4.0 read the saved rank files and replayed every accepted move and example. Counts agreed for legal moves, checks, mates, stalemates and promotions.

| Measure | Novice | Beginner |
| --- | ---: | ---: |
| FEN references, including examples and illustrations | 199 | 146 |
| Board tasks with White / Black to move | 55 / 36 | 50 / 24 |
| Accepted moves | 95 | 77 |
| Accepted captures | 29 | 27 |
| Accepted checks, including mates | 13 | 17 |
| Accepted checkmates | 8 | 5 |
| Accepted castling / en passant | 5 / 2 | 1 / 0 |
| Illustrations | 32 | 19 |
| Worked lines / legal plies | 76 / 177 | 53 / 152 |
| Promotion plies | 4 | 1 |
| Example endings with mate / stalemate / insufficient material | 10 / 2 / 5 | 5 / 1 / 1 |

**Forced outcomes.** For the two Beginner mating-in-two challenges, the validator excluded immediate mate, enumerated every legal first move and every defence, and confirmed the intended first move forces a mate with exactly one defensive reply. The single-move queen and back-rank mates were checked against all legal moves. The three prevention boards were checked by allowing Black the threatened move on the unchanged board. Each threat really would be mate. The false-mate exercise has a legal escape. The last short game has exactly one block, Qd2.

**Material review.** Each accepted move was screened for an immediate legal capture of the moved piece. Capturing back can be intentional. In the new Novice exercises the pawn exchange opens a file and taking a blocking knight would cost a rook. In Beginner, the queen-for-rook trade, recapture count, protected rook pin and discovered check explain what is lost and gained. A forced block can be captured on the next move. The central pawn breaks offer exchanges, and the final queen block permits a forcing recapture. The published orientation and blocked-pawn exercises need the separate editorial review. The scan is a one-reply test supplemented by search, not a proof of optimal play.

**Alternatives and format limits.** V1 permits one source and multiple acceptable destinations. The new exercises accept both safe knight retreats to rank 2, both named king steps off the pin, and both diagonal escapes towards rank 6. Different starting pieces are disambiguated in the instruction. Examples include choosing the b1 knight over the f3 knight on d2 and recapturing with the c-pawn in the opening. No empty-square tap, drag orientation test, free variation tree or promotion-piece selector was added to v1. Promotion choices are represented in UCI replays and questions. The retry text is shared across incorrect destinations.

## Evidence and reuse

- The two import files contain no source or engine fields. The manifest indexes all 345 board references by rank file, division, unit, lesson, section and JSON pointer. All pointers resolve to their stated FEN. Of these, 90 are source or derived positions and 255 are teaching diagrams, examples or opening sequences.
- Ten preserved Novice puzzles and eighteen Beginner puzzles were re-read from 19 original CSV parts. Their IDs and starting FENs are distinct. All 28 have zero stored loss, exact first-move agreement, and complete solutions matching the beginning of the exported Stockfish 19 line. All 74 solution plies and 237 principal-variation plies replayed legally. The 15 White and 13 Black roots use the learner-ready FEN as supplied.
- Separately, Stockfish 17.1 Lite WASM examined 159 unique challenge FENs covering all 165 tasks at depth 10. Up to three lines were compared with separate root searches for any missing accepted move. All 28 selected puzzle roots also agreed with this search on the first move. Scores and alternatives are in the manifest. A finite search does not establish unique optimality. A constrained movement exercise can have other strategically sensible moves.
- All new lessons avoid identical successive diagrams across sections, illustrations and examples. Opening positions can recur for different teaching purposes. Two cross-rank challenge diagrams revisit 1. e4 and the position after 3…Bc5. A standard opening replay is independent of a database ID, even if the same position occurs in the library.

## Human review and import checks

1. Resolve the published-record concerns in the [Novice audit](novice-draft-audit.md). Inspect the relocated rook challenge, lesson ordering and duplicate illustration rendering in staging. Make a separate decision on existing learners and exam eligibility before changing the active path.
2. Test the second play-through of the Beginner final game with the intended audience. It starts at the tactical decision. The longer optional replay supplies the opening history. Test orientation after a side change, legal alternatives, castling, en passant and promotion display.
3. The Django backend and project `manage.py` were unavailable. These commands remain for the platform team in an isolated development environment with the files in the working directory. Neither command has been run here.

```bash
python manage.py import_curriculum_json novice-complete-draft-v2.json
python manage.py import_curriculum_json beginner-complete-draft-v1.json
```

Use dry-run mode only. A successful schema or chess check does not verify database uniqueness, live progression, application rendering or activation behaviour.

## File identity

| File | SHA-256 |
| --- | --- |
| Supplied v1 schema | `9668c71ad3e55e5b2d38aa3deb2a2413474b993785b93f2cd9214626df5f0fd8` |
| Published reference | `ed668b4b9baa5c75d41e53ca9667057ccb5342acc5c04bdfee076e0e31b2658e` |
| Novice v2 | `c1c64e1a9c14840716767a9d166dc69b0517d41491c794ca89738f4469639be7` |
| Beginner v1 | `d53fe880c62f34198e121352d1a4e6c9d7c4ee8741fc2be4bc41b68f3e56907b` |
