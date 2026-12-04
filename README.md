# Matrabhāsha

A prompt workflow that explains introductory computer science concepts in natural, conversational Hindi (Devanagari) to
Hindi-comfortable learners at two knowledge levels: **Beginner** (no programming background) and **Intermediate** (knows
programming basics, wants technical depth), whatever their year or degree. Technical terms stay in English. A second reviewer
prompt checks each answer. The final prompt (v3, Milestone 3) adds a fixed format with an everyday analogy, a common
misconception and practice questions.

Prompt Engineering mini-project, B.Tech CSE 5th semester, Bennett University. Problem Pool ID **C19** (Bilingual explainer).

**Team SyntaxAI (PE-B65-11), batch B65-80, faculty Sonal Kukreja:** Suhani Jain (S24CSEU2709, leader), Khushi Upadhyay (S24CSEU1642),
Amna Khan (S24CSEU1623), Ashima Singh (S24CSEU2720)

## Links and documents
- **Final solution, P1 explainer (Gemini skill "matrabhāsha-v3", Milestone 3):** https://gemini.google.com/customize/skills/d/1QMOzJTtK4ytJ5ftO2KMhNjxWjbMzKR8-?usp=sharing
- **Final solution, P2 reviewer (Gemini skill "matrabhāsha-reviewer"):** https://gemini.google.com/customize/skills/d/1aVq73BYx9yELL8bPekQ9zDKRbKnqcMCH?usp=sharing
- **Milestone 2 prototype, v2 (now a Gemini skill):** https://gemini.google.com/customize/skills/d/1TlIzbCeMuz6TW7b8cdk342ahPaoP_hRO?usp=sharing
- Google replaced Gems with skills in Nov 2026, so the M2 Gem link (`gemini.google.com/gem/1TlIzbCe…`) no longer opens; the same v2 prompt is available at the v2 skill link above. No link exists for v1.
- **Reel (135 s):** https://youtu.be/7ZjnFfg_D7c
- **Milestone 3 report:** [docs/PE-B65-11_B65-80.pdf](docs/PE-B65-11_B65-80.pdf) · **Milestone 3 slides:** [docs/PE-B65-11_B65-80_slides.pdf](docs/PE-B65-11_B65-80_slides.pdf)
- **Milestone 2 report:** [docs/M2_PE-B65-11_Matrabhasha.pdf](docs/M2_PE-B65-11_Matrabhasha.pdf)
- **Supporting document (synopsis):** [docs/SyntaxAI_Synopsis.pdf](docs/SyntaxAI_Synopsis.pdf)
- **Final prompts:** [prompts/final/](prompts/final/) · **Changes since Milestone 1:** [CHANGELOG.md](CHANGELOG.md)

## How to open and run it
The final solution is a two-prompt pipeline: P1 explains, and P2 checks P1's answer and gives a PASS or REVISE verdict. In a real app, a script would run P1 then P2 and show the answer with its verdict. Gemini skills can't be chained, so in this prototype the two steps are run by hand in two chats. P1 is not run again.
1. Open the P1 explainer skill link above and sign in with any Google account.
2. Type, for example, `Concept: Stack | Level: Beginner` (or `Level: Intermediate`).
3. Open the P2 reviewer skill in a new chat and send `CONCEPT: <concept>`, `LEVEL: <level>` and `EXPLANATION:` followed by P1's
   full answer. It replies with JSON scores, quoted errors and PASS or REVISE.
4. Read P1's explanation together with P2's verdict. On REVISE, the quoted errors show which parts of the explanation to read with care. (A small app or script that calls both prompts would do steps 3 and 4 automatically; it is not built yet.)

![Workflow](design/workflow.png)

## How it works
1. The student sends `Concept: <name> | Level: Beginner` (or `Intermediate`).
2. The **explainer prompt** answers. It is developed in versions (v0 baseline → v1 short → v2 guided → v3 final), and each
   version is adopted only after real runs of the previous one show what it gets wrong. See [prompts/README.md](prompts/README.md).
3. With the final prompt (v3), the **reviewer prompt** ([prompts/reviewer_prompt.md](prompts/reviewer_prompt.md)) scores it and returns PASS or REVISE with quoted errors. In Milestone 2 it was pilot-tested once, on the V2 answer for T01.
4. In a real app, a script would run P1 then P2 and show the answer with its verdict. Gemini skills can't be chained, so in this prototype the two steps are run by hand in two chats. There is no automatic rewrite. During testing, team members checked outputs for technical accuracy.

In Milestone 2 the prototype was built as Gemini Gems, **Matrabhāsha v1** and **Matrabhāsha v2**. In Milestone 3 the final prompts are Gemini skills (Google's replacement for Gems): **matrabhāsha-v3** (P1) and **matrabhāsha-reviewer** (P2). Screenshots in [screenshots/](screenshots/). Setup: [build/build_guide.md](build/build_guide.md).

**Model name:** all Milestone 2 runs (V0 to V2, 31 Oct to 1 Nov 2026) were logged as Gemini Flash, the Gemini app's label at the time. In Nov 2026 the app's model picker shows "Hydrogen" (the v3 skill screenshot). Each V3 and V3R run records the model name shown in the app at run time in `evaluation/experiment_log.csv`, so V2 vs V3 differences may partly come from the model change.

## Reproduce the evaluation
- Test set: [test-set/test_set.csv](test-set/test_set.csv) (25 concepts × 2 levels) and [test-set/edge_cases.csv](test-set/edge_cases.csv).
  We ran a fixed 20-case subset (10 concepts × 2 levels) on every version so the versions compare fairly. The other 30 are kept for future testing. They are marked `run_in_experiments = yes` in the test set.
- Conditions: V0 baseline, V1, V2 (plus one reviewer pilot run on T01); V3 and V3R (v3 + reviewer) in Milestone 3.
- Rubric and scores: [evaluation/](evaluation/); V0 vs V3 scores in [evaluation/results.md](evaluation/results.md). Raw model outputs go in [outputs/](outputs/), copied exactly.
- Pilot and demo steps: [build/demo_plan.md](build/demo_plan.md).

## Repository layout
| Folder | Contents |
|---|---|
| `prompts/` | Prompt versions v0–v2 (run in M2), v3 final (M3), reviewer prompt, few-shot examples; `final/` = the two final prompts as in the skills |
| `test-set/` | Test inputs: 50 test cases and 6 edge cases (saved outputs are in `outputs/`) |
| `outputs/` | Raw model outputs and reviewer JSON |
| `evaluation/` | Rubric, scoring guide and sheet, V0 vs V3 results, experiment log, error analysis, student rating form (not run) |
| `design/` | Design description and diagrams |
| `build/` | Prototype build guide and demo plan |
| `docs/` | Milestone 3 report and slides; Milestone 2 report and synopsis (PDF and source) |
| `screenshots/` | Gem and skill setup and demo evidence |

Contribution record: [CONTRIBUTIONS.md](CONTRIBUTIONS.md).

## Status
Milestone 1 submitted. Milestone 2 (submitted 22 Nov 2026): v0, v1 and v2 run on the 20 pilot cases (60 runs) and edge cases E01
to E06 on v1 and v2 (12 runs), plus one reviewer run on T01: 73 runs in
[evaluation/experiment_log.csv](evaluation/experiment_log.csv), error analysis in
[evaluation/error_analysis.md](evaluation/error_analysis.md). v2 passed 11 of 26 test inputs.
Milestone 3: v3 (the final prompt, a Gemini skill) run on the same 20 pilot cases and the 6 edge cases (26 runs, `outputs/v3/`),
and each of the 20 V3 answers checked once by the reviewer skill (V3R, `outputs/reviews/v3/`), all logged in the experiment log.
V0 (baseline) vs V3 (final) was scored on 10 of these inputs (3 of them hard) by Amna and Khushi on 3 criteria: average 9.35/15 for V0
and 13.95/15 for V3 ([evaluation/results.md](evaluation/results.md)). Student ratings were not collected.
All results in this repository come from the team's own runs.

## References
- Bennett University, Prompt Engineering Mini-Project Guidelines, 2026.
- Careers360, "UGC issues guidelines for translation of books in Indian languages".
- Ministry of Education, National Education Policy 2020.
