# Results: V0 vs V3

Scored by Amna and Khushi, each on their own, using `evaluation/scoring_guide.md`. Raw scores are in
`evaluation/team_scoring_sheet.csv` (40 rows). V0 is the plain prompt on Gemini Flash; V3 is the final explainer skill on
Hydrogen. Each total is out of 15 (Technical accuracy + Level fit + Completeness, each 1-5) and is the average of the two
scorers. Hard inputs: T08, T14, T42.

| Input | Concept | Level | V0 Acc | V0 Level | V0 Compl | **V0 /15** | V3 Acc | V3 Level | V3 Compl | **V3 /15** |
|---|---|---|---|---|---|---|---|---|---|---|
| T01 | For loop | Beginner | 4.5 | 2 | 3 | **9.5*** | 5 | 4.5 | 5 | **14.5** |
| T07 | Recursion | Beginner | 4 | 1.5 | 3.5 | **9** | 4.5 | 4.5 | 5 | **14** |
| T08 (hard) | Recursion | Intermediate | 3.5 | 3 | 2.5 | **9*** | 4.5 | 4 | 5 | **13.5** |
| T13 | Pointer | Beginner | 4 | 1.5 | 3 | **8.5** | 3 | 5 | 5 | **13** |
| T14 (hard) | Pointer | Intermediate | 3.5 | 3 | 2.5 | **9*** | 5 | 5 | 5 | **15** |
| T22 | Stack | Intermediate | 3.5 | 3.5 | 3 | **10** | 4.5 | 5 | 5 | **14.5** |
| T38 | Process vs program | Intermediate | 4 | 3 | 3 | **10** | 4 | 4.5 | 5 | **13.5** |
| T42 (hard) | Deadlock | Intermediate | 3 | 3.5 | 3 | **9.5** | 4 | 4 | 5 | **13** |
| T46 | Primary key | Intermediate | 4 | 4 | 3 | **11** | 5 | 5 | 5 | **15** |
| T50 | Normalization | Intermediate | 3 | 3 | 2 | **8** | 4 | 4.5 | 5 | **13.5** |
| **Average** | | | 3.70 | 2.80 | 2.85 | **9.35** | 4.35 | 4.60 | 5.00 | **13.95** |

\* Amna and Khushi differ by 2 on Level fit for V0-T01 (Amna 3, Khushi 1), V0-T08 (4, 2) and V0-T14 (4, 2). The
scorers did not hold an agreement round, so these three are plain averages of the two scores, like every other cell.
This is 3 of 60 score pairs (20 answers x 3 criteria); every other pair differs by 1 or less.

Hard inputs (T08, T14, T42): V0 average 9.17, V3 average 13.83.

## Hallucination (answer states something false as fact)

An answer counts as a hallucination if either scorer marked it Y.

| | Amna | Khushi | **Counted (either scorer)** | Flagged by both |
|---|---|---|---|---|
| V0 (10 answers) | 5 | 8 | **8** | 5 |
| V3 (10 answers) | 3 | 6 | **6** | 3 |

The scorers disagree on 6 hallucination flags (V0-T07, V0-T13, V0-T46, V3-T07, V3-T08, V3-T22); in each case Khushi
marked Y and Amna N. These were not discussed; they are counted as Y under the either-scorer rule above.

## Where V3 is still weak

V3 still has factual overstatements (V3-T38, T42 and T50 flagged by both scorers), misses the `&` and `*` operators in
T13 (accuracy 3 from both), and often runs over the word limit; see `evaluation/error_analysis.md` for the full list.
