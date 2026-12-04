# Changelog (since Milestone 1)

## 2026-12-04
- Milestone 3 report `docs/PE-B65-11_B65-80.pdf` (6 pages, 8 sections) and slides `docs/PE-B65-11_B65-80_slides.pdf` added; linked from the README.
- Contribution % agreed and added to `CONTRIBUTIONS.md`: Suhani 35, Khushi 21, Amna 22, Ashima 22.
- Khushi's V3 and V3R files: review dates added; chat links marked not available (her Gemini Apps Activity was off, so the chats were not saved).

## 2026-12-03
- V0 vs V3 scoring on 10 inputs (T01, T07, T08, T13, T14, T22, T38, T42, T46, T50; hard: T08, T14, T42) by Amna and Khushi on Technical accuracy, Level fit and Completeness: `evaluation/team_scoring_sheet.csv` (40 rows), `evaluation/scoring_guide.md`, results in `evaluation/results.md` (V0 9.35/15, V3 13.95/15).
- Status lines in the README, error analysis, rubric and design updated now that scores exist.
- Final prompts in `prompts/final/` are now the Milestone 3 ones: P1 = v3 explainer, P2 = reviewer v2, exactly as in the two Gemini skills; `prompts/reviewer_prompt.md` matches the reviewer skill word for word.
- V3R reviews for all 20 pilot cases in `outputs/reviews/v3/`; the M2 reviewer pilot moved to `outputs/reviews/v2/T01.md`.
- V3 section of `evaluation/error_analysis.md`; stale Gem, draft and cross-model mentions updated in the README, prompts README, build guide, demo plan, design and synopsis source.

## 2026-12-03
- Wording: the design is a two-prompt pipeline (P1 explains, P2 checks). Gemini skills can't be chained, so the two steps are run by hand; a small app or script that calls both is listed as future work.

## 2026-12-01
- Reviewer loop-back dropped: the reviewer's verdict is shown with the answer and the explainer is not run again.

## 2026-11-28 to 2026-12-01
- v3 adopted (28 Nov) as the Gemini skill "matrabhāsha-v3" (Google turned Gems into skills); reviewer v2 as the skill "matrabhāsha-reviewer".
- V3 runs on the 20 pilot cases and E01–E06 by all four members (`outputs/v3/`), with log rows.

## 2026-11-22
- Milestone 2 report rebuilt in the official 7-section format: `docs/M2_PE-B65-11_Matrabhasha.pdf`.
- Synopsis shortened to 2 pages: `docs/SyntaxAI_Synopsis.pdf`.
- Added `prompts/final/` with the two final prompts (P1 Explainer = v2, P2 Reviewer).
- Removed the old report and synopsis PDFs and outdated planning files (`docs/milestone2_plan.md`, `docs/repo_layout.md`, `docs/video_script.md`); README now lists the prototype, reel and report links; `docs/synopsis.md` matches the 2-page synopsis.

## 2026-11-21
- Gemini app model label updated to Everyday help (4 Hydrogen); logged runs stay Gemini Flash.
- Synopsis: added Scope and Expected outcome; removed the human check before the student sees an answer.

## 2026-11-20
- Repository cleanup: team roles, version history, Gem-only build guide; syllabus check recorded (no changes).

## 2026-11-01
- v0, v1, v2 runs on the 20 pilot cases by all four members; edge cases E01–E06 on v1 and v2 (Ashima).
- Reviewer prompt pilot on T01 (Suhani).
- `evaluation/experiment_log.csv` (73 runs) and `evaluation/error_analysis.md`.

## 2026-10-31
- Gems "Matrabhāsha v1" and "Matrabhāsha v2" built; v0/v1/v2 prompt files and output folders added.

## 2026-10-20
- Second level renamed from "First-year B.Tech" to Intermediate; levels defined by what the learner knows.

## 2026-10-19
- Repository created with README, prompts and test set (Milestone 1).
