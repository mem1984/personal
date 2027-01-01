# Stockfish library audit

All **83 compressed CSVs** passed their manifest byte counts, SHA-256 checks and row counts. Reading the data after each header yielded **6,217,718 records**. All 6,217,718 identified Lichess as the source and had both active and validated flags set. All 6,217,718 contained a nonempty, parseable engine evaluation. This measures the supplied snapshot. No live database was queried.

## Which position to show

In a raw Lichess puzzle the first game move typically sets up the problem. This export already gives the resulting board. Load `fen` as stored and offer `solution[0]` to the learner. Applying it before the question would show the answer and change the side to move.

The FEN active colour was White in 3,221,621 rows and Black in 2,996,097. The first stored move started on a piece of the active colour in all 6,217,718 records. The first move matched `solution_move` in every engine object. On a separate systematic sample of 2,570 rows across all parts, python-chess verified a valid board and a legal first move in every case. The sample took the first row and every 2,500th row in each file. A matching origin alone does not prove legality.

## Engine evidence

| Measure | Records |
| --- | ---: |
| Stockfish 19 | 6,217,718 |
| Depth 14 | 6,217,682 |
| Depth 20 | 34 |
| Depth 24 | 1 |
| Depth 28 | 1 |
| Zero reported first-move loss | 6,215,715 |
| Within the stored 35 cp tolerance | 6,216,786 |
| Over tolerance | 932 |
| Exact first move match with best_move | 6,185,473 |
| solution_is_engine_best set to true | 6,216,786 |
| Boolean differs from direct move comparison | 31,313 |
| Stored solution is a complete prefix of the PV | 4,534,860 |
| Non-null mate_white | 1,984,456 |
| Non-null solution_mate_to_move | 1,985,225 |

**Selection warning.** In 31,313 rows the engine flag is true even though the two first moves differ. The flag agrees in aggregate with the tolerance count. Compare the actual moves. Recorded loss ranges from 0 to 786 cp. A first-move match alone says little about later replies. The principal variation can diverge from the human line, and one line cannot establish uniqueness.

The White score and mate distance use White’s perspective. Solution scores and mate distances use the player to move. A positive White score favours White even when Black moves. Treat a reported mate as a distance, without reading its score sentinel as material.

## Ratings and themes

Puzzle ratings describe solving difficulty. The 500–799 academy guide does not map directly to this scale. Use tags to find candidates, then check piece count, distractions, forced replies and the clarity of the resulting position.

| Puzzle rating | Rows |
| --- | ---: |
| 399–499 | 106,986 |
| 500–799 | 521,400 |
| 800–999 | 803,582 |
| 1000–1199 | 887,071 |
| 1200–1399 | 743,568 |
| 1400–1599 | 726,509 |
| 1600–1799 | 671,579 |
| 1800–1999 | 575,137 |
| 2000–2199 | 478,355 |
| 2200–2399 | 346,462 |
| 2400–3313 | 357,069 |

All 6,217,718 rows had themes. Each of the 73 tags below is counted at most once per record. Rows can have several tags. The right column helps distinguish common motifs from subjects with few accessible examples, particularly underpromotion and castling.

| Theme | All ratings | 500–799 |
| --- | ---: | ---: |
| endgame | 3,121,371 | 283,708 |
| short | 3,117,109 | 225,546 |
| middlegame | 2,800,734 | 207,215 |
| crushing | 2,394,156 | 74,501 |
| mate | 1,976,781 | 411,226 |
| advantage | 1,780,003 | 31,820 |
| long | 1,618,175 | 22,261 |
| onemove | 920,347 | 266,180 |
| matein1 | 917,785 | 266,007 |
| master | 847,614 | 62,066 |
| matein2 | 822,998 | 134,236 |
| fork | 798,143 | 45,296 |
| kingsideattack | 543,732 | 90,139 |
| verylong | 508,168 | 3,628 |
| sacrifice | 469,148 | 16,533 |
| advancedpawn | 387,180 | 17,368 |
| defensivemove | 375,390 | 1,273 |
| pin | 373,102 | 2,384 |
| rookendgame | 335,541 | 31,630 |
| discoveredattack | 314,211 | 6,804 |
| opening | 295,613 | 30,477 |
| deflection | 269,335 | 1,481 |
| quietmove | 260,607 | 4,946 |
| pawnendgame | 230,917 | 10,582 |
| hangingpiece | 226,454 | 28,717 |
| attraction | 225,771 | 524 |
| backrankmate | 209,935 | 74,850 |
| matein3 | 200,354 | 10,843 |
| exposedking | 187,356 | 436 |
| promotion | 150,009 | 11,109 |
| skewer | 137,650 | 8,370 |
| discoveredcheck | 108,796 | 1,174 |
| queensideattack | 94,322 | 10,789 |
| bishopendgame | 85,301 | 2,752 |
| clearance | 81,958 | 324 |
| mastervsmaster | 77,367 | 4,487 |
| intermezzo | 74,413 | 25 |
| queenendgame | 72,788 | 4,540 |
| trappedpiece | 68,235 | 139 |
| pillsburysmate | 67,644 | 19,132 |
| zugzwang | 65,246 | 744 |
| operamate | 63,940 | 16,744 |
| knightendgame | 51,758 | 2,756 |
| queenrookendgame | 46,988 | 9,318 |
| attackingf2f7 | 45,592 | 9,586 |
| capturingdefender | 40,638 | 74 |
| doublecheck | 32,549 | 871 |
| matein4 | 29,342 | 139 |
| smotheredmate | 24,631 | 3,164 |
| epaulettemate | 22,645 | 3,412 |
| interference | 22,398 | 54 |
| xrayattack | 22,191 | 534 |
| equality | 12,878 | 71 |
| hookmate | 10,846 | 750 |
| cornermate | 10,780 | 773 |
| enpassant | 8,756 | 2 |
| swallowstailmate | 8,397 | 962 |
| collinearmove | 7,895 | 2 |
| trianglemate | 7,741 | 241 |
| arabianmate | 7,639 | 1,118 |
| anastasiamate | 7,590 | 1,294 |
| morphysmate | 7,132 | 380 |
| blindswinemate | 6,361 | 181 |
| matein5 | 6,295 | 1 |
| killboxmate | 5,440 | 372 |
| dovetailmate | 4,091 | 129 |
| bodenmate | 3,801 | 1,284 |
| doublebishopmate | 3,796 | 1,482 |
| supergm | 3,243 | 189 |
| castling | 2,528 | 0 |
| vukovicmate | 2,445 | 16 |
| balestramate | 1,364 | 49 |
| underpromotion | 1,150 | 39 |

## Fields and integrity

The common header contains 25 columns. Side to move is embedded in FEN. Scores, moves and principal variations are in the JSON object stored in `engine_evaluation`. The `solution` column holds a JSON array of UCI moves. The puzzle key is `source_puzzle_id` and the exported URL points to the source game.

`id`, `code`, `title`, `prompt`, `source`, `source_puzzle_id`, `source_game_url`, `fen`, `solution`, `rating`, `rating_deviation`, `popularity`, `play_count`, `opening_tags`, `daily_date`, `engine_evaluation`, `engine_evaluated_at`, `validated`, `active`, `explanation`, `educational_takeaway`, `created_at`, `updated_at`, `themes`, `hints`.

| Engine key | Present | JSON null |
| --- | ---: | ---: |
| `depth` | 6,217,718 | 0 |
| `engine` | 6,217,718 | 0 |
| `best_move` | 6,217,718 | 0 |
| `checked_at` | 6,217,718 | 0 |
| `mate_white` | 6,217,718 | 4,233,262 |
| `tolerance_cp` | 6,217,718 | 0 |
| `solution_move` | 6,217,718 | 0 |
| `score_cp_white` | 6,217,718 | 0 |
| `solution_loss_cp` | 6,217,718 | 0 |
| `principal_variation` | 6,217,718 | 0 |
| `solution_mate_to_move` | 6,217,718 | 4,232,493 |
| `solution_is_engine_best` | 6,217,718 | 0 |
| `solution_score_cp_to_move` | 6,217,718 | 0 |
| `depth_14_result` | 34 | 0 |
| `depth_24_result` | 1 | 0 |
| `depth_20_result` | 1 | 0 |

The scan checked row widths, integer ratings, JSON arrays, nonempty solutions, nonempty evaluation objects, FEN field layout, UCI spelling, solution and PV first moves against their respective engine fields, and score perspectives. No parse failures, missing core evaluation keys, missing source IDs, missing game URLs, malformed move strings, missing evaluation timestamps or inconsistent first-move fields were found. A null mate field is normal. Optional deeper result objects were counted by presence. They were not treated as extra puzzles.

Record counts include rows as delivered. The scan did not prove uniqueness of all library games, replay every database line, verify remote URLs, endorse autogenerated explanations or recompute every evaluation. Individual lesson sources require separate legal and instructional review.

## File ledger

Part numbers refer to `stockfish-lichess-library-part-NNN.csv.gz`. Each row below passed its digest, size and record-count comparison against `reports/manifest.json`.

| Part | Data rows | Evaluated | Min rating | Max rating |
| --- | ---: | ---: | ---: | ---: |
| 001 | 75,000 | 75,000 | 399 | 3165 |
| 002 | 75,000 | 75,000 | 399 | 3180 |
| 003 | 75,000 | 75,000 | 399 | 3209 |
| 004 | 75,000 | 75,000 | 399 | 3177 |
| 005 | 75,000 | 75,000 | 399 | 3180 |
| 006 | 75,000 | 75,000 | 399 | 3126 |
| 007 | 75,000 | 75,000 | 399 | 3105 |
| 008 | 75,000 | 75,000 | 399 | 3187 |
| 009 | 75,000 | 75,000 | 399 | 3166 |
| 010 | 75,000 | 75,000 | 399 | 3155 |
| 011 | 75,000 | 75,000 | 399 | 3124 |
| 012 | 75,000 | 75,000 | 399 | 3206 |
| 013 | 75,000 | 75,000 | 399 | 3170 |
| 014 | 75,000 | 75,000 | 399 | 3196 |
| 015 | 75,000 | 75,000 | 399 | 3071 |
| 016 | 75,000 | 75,000 | 399 | 3125 |
| 017 | 75,000 | 75,000 | 399 | 3129 |
| 018 | 75,000 | 75,000 | 399 | 3118 |
| 019 | 75,000 | 75,000 | 399 | 3151 |
| 020 | 75,000 | 75,000 | 399 | 3153 |
| 021 | 75,000 | 75,000 | 399 | 3189 |
| 022 | 75,000 | 75,000 | 399 | 3198 |
| 023 | 75,000 | 75,000 | 399 | 3093 |
| 024 | 75,000 | 75,000 | 399 | 3135 |
| 025 | 75,000 | 75,000 | 399 | 3162 |
| 026 | 75,000 | 75,000 | 399 | 3188 |
| 027 | 75,000 | 75,000 | 399 | 3160 |
| 028 | 75,000 | 75,000 | 399 | 3167 |
| 029 | 75,000 | 75,000 | 399 | 3143 |
| 030 | 75,000 | 75,000 | 399 | 3147 |
| 031 | 75,000 | 75,000 | 399 | 3192 |
| 032 | 75,000 | 75,000 | 399 | 3167 |
| 033 | 75,000 | 75,000 | 399 | 3166 |
| 034 | 75,000 | 75,000 | 399 | 3093 |
| 035 | 75,000 | 75,000 | 399 | 3158 |
| 036 | 75,000 | 75,000 | 399 | 3225 |
| 037 | 75,000 | 75,000 | 399 | 3225 |
| 038 | 75,000 | 75,000 | 399 | 3150 |
| 039 | 75,000 | 75,000 | 399 | 3147 |
| 040 | 75,000 | 75,000 | 399 | 3191 |
| 041 | 75,000 | 75,000 | 399 | 3112 |
| 042 | 75,000 | 75,000 | 399 | 3167 |
| 043 | 75,000 | 75,000 | 399 | 3126 |
| 044 | 75,000 | 75,000 | 399 | 3313 |
| 045 | 75,000 | 75,000 | 399 | 3151 |
| 046 | 75,000 | 75,000 | 399 | 3211 |
| 047 | 75,000 | 75,000 | 399 | 3125 |
| 048 | 75,000 | 75,000 | 399 | 3251 |
| 049 | 75,000 | 75,000 | 399 | 3132 |
| 050 | 75,000 | 75,000 | 399 | 3146 |
| 051 | 75,000 | 75,000 | 399 | 3101 |
| 052 | 75,000 | 75,000 | 399 | 3132 |
| 053 | 75,000 | 75,000 | 399 | 3173 |
| 054 | 75,000 | 75,000 | 399 | 3127 |
| 055 | 75,000 | 75,000 | 399 | 3100 |
| 056 | 75,000 | 75,000 | 399 | 3166 |
| 057 | 75,000 | 75,000 | 399 | 3166 |
| 058 | 75,000 | 75,000 | 399 | 3161 |
| 059 | 75,000 | 75,000 | 399 | 3157 |
| 060 | 75,000 | 75,000 | 399 | 3178 |
| 061 | 75,000 | 75,000 | 399 | 3123 |
| 062 | 75,000 | 75,000 | 399 | 3112 |
| 063 | 75,000 | 75,000 | 399 | 3177 |
| 064 | 75,000 | 75,000 | 399 | 3162 |
| 065 | 75,000 | 75,000 | 399 | 3132 |
| 066 | 75,000 | 75,000 | 399 | 3237 |
| 067 | 75,000 | 75,000 | 399 | 3165 |
| 068 | 75,000 | 75,000 | 399 | 3133 |
| 069 | 75,000 | 75,000 | 399 | 3097 |
| 070 | 75,000 | 75,000 | 399 | 3177 |
| 071 | 75,000 | 75,000 | 399 | 3145 |
| 072 | 75,000 | 75,000 | 399 | 3140 |
| 073 | 75,000 | 75,000 | 399 | 3228 |
| 074 | 75,000 | 75,000 | 399 | 3149 |
| 075 | 75,000 | 75,000 | 399 | 3188 |
| 076 | 75,000 | 75,000 | 399 | 3171 |
| 077 | 75,000 | 75,000 | 399 | 3144 |
| 078 | 75,000 | 75,000 | 399 | 3119 |
| 079 | 75,000 | 75,000 | 399 | 3157 |
| 080 | 75,000 | 75,000 | 399 | 3151 |
| 081 | 75,000 | 75,000 | 399 | 3194 |
| 082 | 75,000 | 75,000 | 399 | 3154 |
| 083 | 67,718 | 67,718 | 399 | 3091 |
