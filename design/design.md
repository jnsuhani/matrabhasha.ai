# Matrabhāsha: prompt and solution design

## 1. What the system does
**Input:** an introductory CS concept + a level: Beginner (no programming background) or Intermediate (knows programming
basics, wants technical depth). Levels are about what the learner knows, not their year or degree.
**Output:** a natural-Hindi explanation in 5 fixed sections (explanation, analogy, key terms, misconception, practice),
checked by a second reviewer prompt that gives a PASS/REVISE verdict. The design is a two-prompt pipeline: in a real app, a script would run P1 then P2 and show the answer with its verdict. Gemini skills can't be chained, so in this prototype the two steps are run by hand in two chats.

## 2. Task decomposition
The one big task ("explain this in Hindi") is split into smaller prompt tasks. The explainer prompt grows in versions
(v0 → v3, see section 4), so the version in brackets says when each part is added.

| Step | Who/what | Prompt technique |
|---|---|---|
| 1. Read input, check it's a valid CS concept and level | Explainer prompt (v3) | Input validation, refusal rule |
| 2. Write explanation at the right depth | Explainer prompt (v1 level, v2 level definitions, v3 limits) | Role + audience-aware prompting, level constraints |
| 3. Handle technical terms | Explainer prompt (v2 keep English, v3 gloss) | Constraint: English term + Hindi gloss |
| 4. Keep format fixed | Explainer prompt (v3 format + example) | Structured output, few-shot example |
| 5. Check accuracy, terms, tone, level, format | Reviewer prompt (separate chat) | Prompt chaining, LLM-as-judge, JSON output |
| 6. Show the explanation with the verdict and quoted errors | A script in a real app; run by hand in this prototype (Gemini skills can't be chained) | Transparency: the verdict travels with the answer |

During testing, team members checked outputs for technical accuracy.

## 3. Workflow diagram
Image version: `workflow.png` (ready for slides/report) and `workflow.svg` (editable). It shows the final workflow (v3 skill + reviewer skill). The input check, 5-section format and reviewer step arrive with v3 (the reviewer was pilot-tested once on a V2 answer in M2); v1 and v2 were just "input → explainer → answer".

```mermaid
flowchart TD
    U[Student types: Concept + Level] --> V{Valid CS concept<br/>and level?}
    V -- No --> Q[Ask to clarify, in Hindi]
    Q --> U
    V -- Yes --> E[Explainer prompt<br/>v3 skill, final]
    E --> O[Draft answer<br/>5 sections from v3]
    O --> R[Reviewer prompt<br/>separate chat, JSON scores R1-R6]
    R --> S[Hindi explanation with PASS / REVISE verdict<br/>and quoted errors; P1 then P2 run by hand<br/>in this prototype, by a script in a real app]
```

## 4. Prompt architecture: the version ladder
Each version keeps everything from the one before and adds only what the previous version's real failures showed was needed.

```mermaid
flowchart LR
    V0[v0 baseline<br/>one line] -->|M1 problems| V1[v1 short<br/>+ teacher role,<br/>learner level]
    V1 -->|v1 error analysis| V2[v2 guided<br/>+ natural Hindi, keep English terms,<br/>level definitions]
    V2 -->|v2 error analysis| V3[v3 final<br/>+ level limits and word budgets, term gloss, 5-section format,<br/>accuracy and edge-case rules, one code block,<br/>two few-shot examples]
    V3 --> R[Reviewer prompt v2<br/>verdict shown with the answer;<br/>pilot-tested on V2 T01]
```

The arrows are the evidence steps: a version is only adopted after the previous one has been run, scored and its failures
logged in `evaluation/error_analysis.md`. v2 was adopted after the v1 runs and v3 (28 Nov 2026) after the v2
error analysis.

## 5. Evaluation flow
```mermaid
flowchart LR
    T[Pilot: 10 concepts x 2 levels] --> V0[V0 baseline]
    T --> V1[V1 short prompt]
    V1 --> EA1[Error analysis] --> V2[V2 guided prompt]
    V2 --> EA2[Error analysis] --> V3[V3 + reviewer verdict V3R in M3,<br/>same 20 cases + 6 edge cases]
    V2 -.-> RP[Reviewer pilot<br/>1 case: T01]
    V3 --> V3R[Reviewer on each V3 answer<br/>20 reviews]
    V0 --> SC[Rubric scores V0 vs V3<br/>10 inputs, 2 scorers, 3 criteria]
    V3 --> SC
```
Scores: `evaluation/results.md`.

## 6. Interface
No-code prototype in the Gemini app. Milestone 2: Gemini Gems "Matrabhāsha v1" and "Matrabhāsha v2" (runs logged as Gemini Flash). Milestone 3: two Gemini skills (Google's replacement for Gems), "matrabhāsha-v3" (P1 explainer) and "matrabhāsha-reviewer" (P2 reviewer); the model picker showed "Hydrogen" for all V3 and V3R runs.
The student just types `Concept: Stack | Level: Beginner`. The reviewer is a separate prompt run after the explainer's answer (pilot run on V2 T01: `outputs/reviews/v2/T01.md`).
See `build/build_guide.md`.

## 7. Responsible-AI design choices
- No personal data: inputs are only concept names.
- Hallucination: accuracy rules in the prompt + reviewer prompt. During testing, team members checked outputs for technical accuracy.
- Bias/inclusion: analogies from everyday Indian life, not region- or religion-specific.
- Copyright: outputs are generated; the team's few-shot examples are original. No textbook text is pasted in.

## How to view the mermaid diagrams
GitHub shows them automatically. Elsewhere, paste a block into https://mermaid.live and export PNG.
