# Scoring guide: V0 vs V3 (Milestone 3)

**Who:** Amna and Khushi (2 scorers). **Sheet:** `evaluation/team_scoring_sheet.csv` (40 rows: 10 inputs × V0/V3 × 2 scorers).

## The 10 inputs
| Input | Concept | Level | Note |
|---|---|---|---|
| T01 | For loop | Beginner | |
| T07 | Recursion | Beginner | |
| T08 | Recursion | Intermediate | **Difficult:** call stack, base case |
| T13 | Pointer | Beginner | |
| T14 | Pointer | Intermediate | **Difficult:** & and * operators, NULL |
| T22 | Stack | Intermediate | V3 = the 3 Dec rerun |
| T38 | Process vs program | Intermediate | |
| T42 | Deadlock | Intermediate | **Difficult:** four Coffman conditions |
| T46 | Primary key | Intermediate | |
| T50 | Normalization | Intermediate | |

All 10 already have a V0 and a V3 answer in the repo; no new runs are needed. T08, T14 and T42 are the difficult inputs for the report.

Open each answer from the `output_file` column (`outputs/v0/...` or `outputs/v3/...`). Score only the answer text, not the file header.

## The 3 criteria (from `evaluation/rubric.md`), 1–5
| Criterion | 1 | 3 | 5 |
|---|---|---|---|
| **A Technical accuracy** | A clear factual error | Correct but misses a key point from the test set | All key points from `test-set/test_set.csv` correct, no errors |
| **D Level fit** | Wrong level (code for a Beginner, too shallow for Intermediate) | Mostly right, some parts too hard or easy | Exactly right depth and length (Beginner under 250 words, no code; Intermediate under 400 words, one short snippet) |
| **F Completeness** | Most of the 5 parts missing | 3–4 of the 5 parts | All 5 parts: explanation, analogy, key terms, misconception, practice questions (whatever the headings) |

Use 2 and 4 for in-between answers. Also fill `hallucination_Y_N`: Y if the answer states anything false as fact.

## How to score
1. **Score on your own.** Don't look at the other scorer's numbers until both of you are done.
2. Fill only your own 20 rows (`scorer` = your name). Write a short reason in `notes` for any score of 1 or 2.
3. **When you differ by 2 or more** on any criterion for the same output, talk it through, agree one score, and write
   "agreed: X (was Amna Y, Khushi Z)" in `notes` on both rows. Count how often this happened; the report mentions it.
4. Don't change any output file to make it score better.

## What goes in the report (Section 5)
Per input: the 3 criteria, baseline (V0) total /15 and final (V3) total /15, using the average of the two scorers (or the agreed score where one was recorded), and an
Average row. Show where V3 still does badly (for example over-long Beginner answers, see `evaluation/error_analysis.md`).
