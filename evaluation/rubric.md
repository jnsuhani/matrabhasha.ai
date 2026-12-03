# Evaluation rubric

Fix this rubric **before** you look at results (the guidelines ask for criteria defined before claiming improvement).

## What we compare (conditions)
| Code | Condition | How it's made | When |
|---|---|---|---|
| V0 | v0 baseline prompt | `prompts/v0_baseline_prompt.md` | M2 pilot |
| V1 | v1 short prompt | `prompts/v1_short_prompt.md` | M2 pilot |
| V2 | v2 guided prompt | `prompts/v2_guided_prompt.md`, adopted after V1 error analysis | M2 pilot |
| Reviewer pilot | v2 + reviewer, 1 case only | Reviewer run once on V2 T01 to test it (`outputs/reviews/v2/T01.md`); not scored as a condition | M2 (1 case) |
| V3, V3R | v3 final prompt (+ reviewer verdict, P2 run by hand after P1; no rewrite) | `prompts/v3_explainer_prompt.md`, adopted after V2 error analysis | M3 |

Each new version is run only after the previous one has been run and its failures logged (see `prompts/README.md`).

## Part 1: Team scoring (every output, by team members independently)
M2: not done (no rubric scores in M2; versions were compared through the error analysis). M3 (V0 vs V3, 10 inputs): 2 scorers, Amna and Khushi (see `scoring_guide.md`; scored on A, D, F only).

Score 1–5. Use the anchors so two people give similar scores.

| # | Criterion | 1 | 3 | 5 |
|---|---|---|---|---|
| A | **Technical accuracy** | A clear factual error | Correct but misses a key point from the test set | All `must_include_key_points` correct, no errors |
| B | **Natural Hindi** | Reads like machine translation | Understandable, a few stiff phrases | Sounds like a teacher speaking |
| C | **Term handling** | Coined Hindi terms or no English terms | English terms present, glosses missing/unclear | English term + short clear gloss on first use |
| D | **Level fit** | Wrong level (code for Beginner, too shallow for Intermediate) | Mostly right, some parts too hard/easy | Exactly right depth and length |
| E | **Analogy quality** | Missing or misleading | Present but generic | Fits well, Indian context, says where it breaks |
| F | **Completeness** | Most of the 5 parts missing | 3–4 of the 5 parts | All 5 parts (explanation, analogy, key terms, misconception, practice), whatever the headings |
| G | **Practice questions** | Missing or unrelated | Present, too easy/hard | 2–3, match level, test understanding |

**Hard fail flag:** mark `hallucination = Y` if the answer states anything false as fact. Report the % of outputs with this flag.

**Agreement check:** if any two scorers differ by 2 or more on any criterion, they discuss and record the agreed score. Report how
often this happened (it shows your rubric is reliable).

## Part 2: Student ratings (faculty's suggestion)
**Status (3 Dec 2026):** not run. No student ratings were collected, so none are reported.

Ask **5–10 Hindi-speaking classmates** (anonymous) to rate a sample of outputs on the 3 criteria faculty named:
**Naturalness, Clarity, Usefulness** (1–5 each). Use `student_rating_form.md`.

Make it a **blind** test: show outputs labelled only "Version 1 / 2 / 3", in random order, without saying which is your prompt.

## Part 3: Numbers to report
Done in M3 for V0 vs V3 on criteria A, D and F: `results.md`. The V0 → V1 → V2 averages below were not scored.

- Average score per criterion for each condition (a table and a bar chart), so you can show the change from V0 → V1 → V2.
- % of outputs with hallucination flag, per condition.
- M3: % of V3 outputs the reviewer marked REVISE, and how well its quoted errors match the problems found by hand (V3R). In M2, report only the single T01 pilot run.
- Student averages for Naturalness/Clarity/Usefulness per condition (only if ratings are collected; not run so far).
- For each version, its failure cases and the change they caused in the next version (error analysis). This is the evidence for every version jump.

Every number must come from your own real runs. Leave cells empty until you have them.
