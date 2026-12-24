# Enterprise curriculum sample review

## Scope and result

Reviewed the ten unit drafts in `docs/chess-academy-10-draft-units.zip` against the current v1 unit schema, the platform's chess-position rules, the sample's provenance, and the proposed rank/division progression. This is a content review for the pilot, not editorial approval for publication.

The ten drafts are useful curriculum samples and have varied teaching approaches. They cover coordinates and movement, check and mate, tactical themes, opening decisions, pawn endings, pawn structure, defence, rook endings, opening preparation, and promotion. The levels are hypotheses for the academy path; puzzle ratings do not certify player strength or rank.

## Validation completed

- All 10 unit objects pass the current `curriculum-import-v1.schema.json` unit definition.
- All 58 board challenge destinations were checked for legality. FENs and the 39 worked-example move sequences (161 moves) were checked with `python-chess`.
- The 100 question prompts are distinct, answer indexes are in range, and answer positions are distributed across all three options (34, 33, 33).
- All 208 provenance pointers in `puzzle-provenance.json` resolve to their stated unit locations.
- The sample itself is not an importable rank bundle: it has ten isolated unit objects across nine ranks, not all five divisions for any one rank.

## Editorial findings

1. **Novice sample — Read a square, trace a line:** a strong concrete start. Coordinate reading, line blocking, capture and a bishop diagonal are demonstrated with interactive moves. The board view rotation question correctly teaches that a square keeps its name.
2. **Beginner — What can the king still do?:** the check and mate progression is suitable for a beginner. Keep the explanation explicit that a checking piece can be captured only if the destination is safe.
3. **Apprentice — Two targets, three tactics:** offers real variety across fork, pin and skewer. The instructor should review the sequence explanations and material claims in the comparison lines before publication.
4. **Intermediate — Opening tempi:** the candidate-move and forcing-reply framing is useful. Check that learners can distinguish a tactical exception from a general opening rule.
5. **Intermediate — Pawn tempi:** good coverage of opposition, en passant and promotion races. The UI must make the en passant timing and promotion choice visible; the v1 challenge target itself stores only a from-square and destination.
6. **Advanced — Isolated d-pawn:** useful two-sided treatment of the structure. This material needs a chess editor to verify the resulting exchanges and long-term evaluation, beyond checking move legality.
7. **Expert — Forcing defence:** the focus on opponent replies is appropriate. Review the annotated variations for whether the suggested defence is forced or merely one adequate option.
8. **Master — Rook exits:** calculation is varied and appropriately demanding. Review the claimed pawn-ending outcomes with an engine and a human endgame editor.
9. **International Master — Sicilian preparation:** retain this as a branch-reading and note-writing exercise. The source audit itself cautions that these are puzzle studies, not validated repertoire recommendations. Do not present the branches as authoritative opening theory without a specialist review.
10. **Grandmaster — Promotion proof:** the stalemate and promotion ideas are promising, but the v1 board challenge cannot grade which promotion piece was chosen. The annotated examples and knowledge questions can teach the choice; verify the actual board UI before using this as a scored underpromotion task.

The archive's own audit correctly limits its data claim to 225,000 records (3.62% of the 6,217,718-row manifest). It does not establish evaluation coverage for the rest of the library. Its candidate selection is traceable and has strong recorded engine agreement, but engine agreement and legal replay do not prove that a position is pedagogically clear or uniquely instructive.

## Complete Novice pilot bundle

Created `novice-rank-draft-v1.json` as a complete draft rank, with one required unit in each division:

| Division | Unit |
|---|---|
| V | Read a square, trace a line (enterprise sample) |
| IV | Move each piece |
| III | Check and legal replies |
| II | Castling, en passant and promotion |
| I | Finish with checkmate |

The resulting bundle has 5 units and 16 lessons. Every lesson includes an interactive board challenge, two knowledge questions, and a replayable worked example. The rank path and every unit/lesson remain unpublished (`division_path_active: false`).

Validation results:

- Full rank bundle passes `curriculum-import-v1.schema.json`.
- Django importer dry run: **5 units and 16 lessons validated; no changes made**.
- During validation, two sparse teaching positions initially placed a queen on a diagonal attacking the non-moving king. Those positions were corrected by moving the black king to a8, then the schema and importer dry run passed.

## Before importing or publishing

1. Preview the 16-lesson Novice path in the site and verify castling and promotion interactions, lesson flow, feedback, and board coordinates.
2. Have a chess editor review the tactical and endgame claims in the ten enterprise samples, especially units 6–10.
3. If we accept the Novice content, import the draft bundle with `--apply` only after review. Keep the rank inactive and all content unpublished until editorial approval.
4. A full curriculum still needs at least one approved required unit in every division of every rank, plus explicit learning outcomes and prerequisites for the complete progression.
