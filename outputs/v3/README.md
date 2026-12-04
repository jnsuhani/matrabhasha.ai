# v3 outputs (Milestone 3)

Answers from the final explainer prompt, the Gemini skill "matrabhāsha-v3" (model picker "Hydrogen"), on the 20 pilot cases
(T01–T50 subset, `run_in_experiments = yes`) and the 6 edge cases E01–E06. Each file starts with the same block: case, concept,
level, skill and model, run date, who ran it, the input, the chat link, then the answer copied unchanged.

Notes:
- `$...$` in T02 and T08: Gemini shows math such as O(n) as normal notation on screen; the `$` signs only appear in copied text.
- Amna's and Ashima's answers were copied as plain text; Markdown headings and code fences were restored without changing words.
- T22 is a rerun (3 Dec 2026): the first T22 file had been edited by hand after the run (commit cd2ea2d), so it was replaced.
- Khushi's files (T10, T13, T14, T21, T22) have no chat link: her Gemini Apps Activity was off, so the chats were not saved; the outputs were copied from the chat at run time.

Log rows: `V3-<id>` in `evaluation/experiment_log.csv`. Failures: `evaluation/error_analysis.md`, "v3 failures (M3)".
