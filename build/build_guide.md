# Build guide: making the prototype

The prototype is two no-code Gemini chatbots built from our prompts. In Milestone 2 they were Gemini **Gems**
("Matrabhāsha v1", "Matrabhāsha v2"). In Nov 2026 Google turned Gems into **skills**: old Gems became view-only and "New Gem"
was disabled, so the Milestone 3 prompts live in two Gemini skills. Menu names change sometimes; if a button has moved,
look for "Skills" under Customize.

## Gemini skills (Milestone 3, final)
1. Go to https://gemini.google.com and sign in (a personal Google account is safest).
2. Open **Customize → Skills → New skill**.
3. **P1 explainer:** name `matrabhāsha-v3`. **Instructions:** paste the box from `prompts/final/P1_explainer.md` exactly.
   Save. Test it in a new chat: `@matrabhāsha-v3`, then `Concept: Stack | Level: Beginner`.
   Live skill: https://gemini.google.com/customize/skills/d/1QMOzJTtK4ytJ5ftO2KMhNjxWjbMzKR8-?usp=sharing
4. **P2 reviewer:** name `matrabhāsha-reviewer`. **Instructions:** paste the skill box from `prompts/final/P2_reviewer.md` exactly.
   Save. Use it in a **new chat**: `@matrabhāsha-reviewer`, then send CONCEPT, LEVEL and the explainer's answer (message
   format in `prompts/final/P2_reviewer.md`).
   Live skill: https://gemini.google.com/customize/skills/d/1aVq73BYx9yELL8bPekQ9zDKRbKnqcMCH?usp=sharing
5. Screenshot each skill's setup page. These are evidence for the build. Save to `screenshots/`.
6. Model: the Gemini app's model picker showed "Hydrogen" for all V3 and V3R runs.

## Gemini Gems (Milestone 2, history)
v1 and v2 were built as Gems: **Gems → New Gem**, name `Matrabhāsha v1` / `Matrabhāsha v2`, instructions = the box from
`prompts/v1_short_prompt.md` / `prompts/v2_guided_prompt.md`. The v2 Gem was converted to a skill when Google made the change:
https://gemini.google.com/customize/skills/d/1TlIzbCeMuz6TW7b8cdk342ahPaoP_hRO?usp=sharing

Only Gemini was used. No ChatGPT custom GPT or Claude project was built, and no cross-model runs were done.

## Keep the build reproducible
- The exact text pasted into each tool must match a file in `prompts/`. If you change a skill, change the file and add a row to the
  version history table in `prompts/README.md`.
- To run an older version for comparison (for example V0 or V1 after you've moved on), use a normal new chat and paste that
  version as the first message, so the skill can stay on the latest version.
- Write the model and date of every run in `evaluation/experiment_log.csv` (models change over time).

## Saving outputs
For every run, copy the answer into `outputs/<version>/<test_id>.md` (for example `outputs/v1/T07.md`) and add a row in the
experiment log. Copy-paste the text exactly; don't fix anything by hand, since the evaluation must show what the model really produced.
