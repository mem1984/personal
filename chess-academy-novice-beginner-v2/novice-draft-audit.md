# Novice · published-course audit and review decisions

[Review bundle](novice-complete-draft-v2.json) · [Course sequence](curriculum-blueprint.md) · [Test results](validation-report.md)

**Review basis**  `novice-published-reference.json` from Downloads, SHA-256 `ed668b4b9baa5c75d41e53ca9667057ccb5342acc5c04bdfee076e0e31b2658e`. The export describes an active rank, 15 required published units and 50 published lessons. The two older unpublished copies were excluded as baselines. In particular, the export’s revised rook replay ending on d5, bishop blocker question, home-rank instructions, point-value question and check feedback survive the conversion.

**Decision**  Add two required draft units with three lessons each. The published course covers all nine requested skill areas. The two gaps are recognizing a threat before being told what to protect and continuing a quiet game when there is no immediate mate. Adding another introduction to movement, castling or mating shapes would duplicate existing work.

## What had to change for v1

The supplied export raised 51 additional-property errors against the unmodified v1 schema. The following reversible representation changes preserve the instructional material.

| Field | Disposition in the review file |
| --- | --- |
| Lesson `order` in 50 records | All 50 values equal their zero-based array index. V1 permits order on units only. The lessons remain in that precise sequence, and the original values are recorded by slug in the provenance reference block. |
| `novice-v-friendly-block` illustration 1 | V1 accepts only a FEN and caption on an illustration. The illustration retains both. Its challenge, including the complete prompt, retry, success, FEN, source and destinations, is now section 2’s challenge. The added section is headed “Along the same rank” and reuses the published caption as its body. |
| Rank activation | The export says true. The review file says false as required. Nothing was applied. |

**Preservation test passed.** Removed the two new units from a copy in memory, restored the activation flag and the lesson-order fields, and moved the extra challenge back to the illustration. The complete resulting JSON object equalled the published export. No published unit or lesson changed its slug, prerequisite, required status, publication flag, wording, question key, board position or example move. JSON formatting and object-key order do not affect this comparison. The supplied source file remains untouched.

## Audit by division

| Division | Published evidence | Practice and duplication finding | Decision |
| --- | --- | --- | --- |
| V | Coordinates, both seats, turn order, rook and bishop paths, friendly blockers and opening lines. | Returning to a familiar starting position is justified when the question changes from setup to movement. A move alone cannot prove that a learner can orient a physical board. | Keep 3 units. Review the converted rook task and test a flipped display. |
| IV | Every piece moves or captures. Pawn traffic, recaptures, exchange value and defending a knight are explicit. | The learner usually knows the target. A separate values quiz would retest terminology without improving recognition. | Keep 3 units. Let the mixed board work in III carry the next step. |
| III | All three responses to check, stalemate, pins, hidden defenders and notation. | A legal reply to one check does not show that the learner can notice a new pawn attack or distinguish two simultaneous threats. | Add `novice-iii-notice-the-threat` after notation. An advancing pawn changes targets twice, a rook’s file opens, then a knight must answer a check while escaping attack. |
| II | Castling history and route, en passant in both directions, explicit promotion examples, centre play, pawn support, interception and races. | The distinction between an available special move and a good move merits coaching. Another identical special-move exercise would add little. | Keep 3 units. Retain the promotion replay and test piece selection separately in the app. |
| I | Mate, avoiding stalemate, flight squares, one forced block, building and stopping an attack on f7 and the corresponding finish on f2. | The final transfer still rewards a queen mate. A slow opening with no immediate win tests different judgement. | Add `novice-i-quiet-decisions` after the existing final game. Replay a d-pawn opening, meet a pin, develop a bishop and castle. |

## Published inventory

The order below is the order of the preserved units. The blueprint lists all lesson objectives. Each unit in this table remains published with its lessons.

| Division | Published unit slug | Lessons | Existing prerequisite |
| --- | --- | ---: | --- |
| Division V | `novice-v-read-the-board` | 3 | None |
| Division V | `novice-v-starting-position` | 3 | `novice-v-read-the-board` |
| Division V | `novice-v-open-lines` | 3 | `novice-v-starting-position` |
| Division IV | `novice-iv-move-each-piece` | 4 | `novice-v-open-lines` |
| Division IV | `novice-iv-pawn-routes` | 3 | `novice-iv-move-each-piece` |
| Division IV | `novice-iv-safe-captures` | 3 | `novice-iv-pawn-routes` |
| Division III | `novice-iii-check-and-replies` | 5 | `novice-iv-safe-captures` |
| Division III | `novice-iii-protect-your-king` | 3 | `novice-iii-check-and-replies` |
| Division III | `novice-iii-read-a-game` | 3 | `novice-iii-protect-your-king` |
| Division II | `novice-ii-special-moves` | 4 | `novice-iii-read-a-game` |
| Division II | `novice-ii-opening-habits` | 3 | `novice-ii-special-moves` |
| Division II | `novice-ii-pawn-endings` | 3 | `novice-ii-opening-habits` |
| Division I | `novice-i-mate-and-stalemate` | 3 | `novice-ii-pawn-endings` |
| Division I | `novice-i-last-reply` | 4 | `novice-i-mate-and-stalemate` |
| Division I | `novice-i-first-game` | 3 | `novice-i-last-reply` |

## Proposed edits for a later editorial decision

These are **flags only**. Keep the published wording untouched until the owner approves an edit. A move can be legal for a narrow drill while being unattractive in a game. The cited variations were replayed from the published positions.

| Priority and lesson | Evidence and recommendation |
| --- | --- |
| High · `novice-v-corners` | Rh1 satisfies the setup task but leaves both rooks exposed. Black can play …Rxa1+ and after Ke2 take on h1. The worked line instead plays …Ra7. Consider a setup-only board without opposing rooks or add an explicit reminder that this is a placement drill. |
| High · `novice-iv-locked`, section 2 | d5 uses the newly available square but …e3, d6, …e2, d7, …e1=Q+ lets Black promote first. Separate the legality question from the racing choice, or change the distances in an approved edit. |
| Medium · `novice-v-friendly-block`, exported illustration task | …Rd5 is legal and demonstrates horizontal movement. It leaves the b4 pawn exposed to axb4. The later converted section and illustration share a diagram because the task originally belonged to it. Confirm the player shows that relationship clearly. |
| Medium · `novice-iv-chain` | c3 builds the requested support. White could also take the attacker with dxe5. Consider asking learners to compare that option after the support demonstration. |
| Medium · `novice-ii-en-passant` | …dxe3 en passant is legal and time-limited. In this position the independent search prefers …d3. Reinforce that the special capture is optional. |
| Wording · `novice-iii-give-check`, question 2 | The phrase suggesting the king on a1 supports an attack on h7 can confuse a new player. The keyed answer and explanation correctly allow …Kxh7. Consider describing the king as too far away to help. |

The second capture in `novice-v-read-the-board-rook` permits a king recapture and the lesson says so. The bishop-for-rook trade in `novice-iv-count-trade` gains about two points. The unguarded rook check in `novice-iii-give-check` demonstrates that a check can fail. In `novice-i-last-block` the only defence postpones mate by one move. Preserve those intentional costs.

Four challenge boards recur within the published rank. The starting array tests setup and knight movement. The board after 1. e4 e5 tests turn order and notation. The board after 2. Nf3 tests notation and development. A sparse king-and-rook position tests a king step and later castling. No repeated source puzzle crosses lesson boundaries.

## Activation and migration decisions

**Do not apply the draft to the active Novice rank.** An import can update existing slugs, replace lesson children and change activation in the same transaction. The draft’s false activation value is for review. A staging import must also confirm persistence of lesson order and rendering of the relocated illustration challenge.

1. **Choose the effective cohort.** Recommended policy is to preserve completed divisions, passed checkpoints, existing exam eligibility and graduated ranks. Offer missed additions as catch-up material for those learners. Apply the new required gates to entrants on the new course version. This policy requires platform support outside the v1 JSON.
2. **Decide how to treat work in progress.** Specifically consider learners already in III, learners in II who passed the earlier III, and learners who finished I and unlocked an exam. Without versioning or credited checkpoints, a new required unit can block advancement or re-lock an exam. The preserved first unit of II still names the published notation unit. The all-required division rule enforces the new III checkpoint.
3. **Rehearse on an isolated copy.** Snapshot the current course and learner progress. Run both dry runs, compare upserts, test that new records stay unpublished, and verify that IDs, attempts, XP and exam snapshots survive. Exercise the cohorts above and a new learner. Test rollback before scheduling any cutover.
4. **Separate approval from activation.** Review the additional lessons, approve the migration and prepare an explicit release version. The importer guide requires every required unit to be published before activation. If the platform needs a maintenance window to change an active gate, the platform owner must plan and approve it separately. No live switch was changed here.
