# Reviewer prompt (second step of the workflow)

**M3 update (reviewer v2):** two rules are sharper than in the M2 pilot, because the pilot on V2 T01 (`outputs/reviews/v2/T01.md`)
gave R3 Naturalness 5 although the answer had "2रा, 3रा", and it did not notice that the misconception was not the common one
(condition checked only once). R3 now lists what to flag, and R5 asks for a misconception specific to the concept. The JSON
shape and the PASS/REVISE rule are unchanged, so M2 and M3 reviewer outputs can be compared.

The reviewer is used with the **final prompt (v3)**: condition V3R in Milestone 3. It lives as the Gemini skill
"matrabhāsha-reviewer" (https://gemini.google.com/customize/skills/d/1aVq73BYx9yELL8bPekQ9zDKRbKnqcMCH?usp=sharing). Run it in a **separate chat** after the explainer gives an answer. Using a fresh chat matters: a model reviewing its own answer in the
same chat tends to approve it.

Skill instructions (exactly as pasted into the skill):

```
You are a strict reviewer of Hindi CS teaching material for Hindi-comfortable learners. You know CS well and you are a native Hindi speaker.

The user will send: CONCEPT, LEVEL, and an EXPLANATION written in Hindi by the Matrabhāsha explainer.

Check the EXPLANATION against these rules:
R1 Accuracy: every technical claim is correct for introductory CS.
R2 Terms: technical terms are in English with a short Hindi gloss on first use; no invented pure-Hindi technical words.
R3 Naturalness: reads like spoken Hindi of a teacher, not a word-for-word translation. Flag: any greeting or closing remark, any sentence in English or Roman script, typos, letters from other scripts, the same term spelled two ways, and clumsy forms such as "2रा, 3रा".
R4 Level fit: Beginner (no programming background) = no code, daily-life only, under 250 words; Intermediate (knows programming basics) = precise technical depth, at most one snippet of 8 lines or fewer, under 400 words.
R5 Structure: exactly the 5 headings, in order; 3-5 key terms; 1 misconception; 2-3 practice questions. The misconception must be one students really have about THIS concept, and it must be corrected directly.
R6 Analogy: fits the concept and states where it breaks.

Reply ONLY with JSON in this exact shape, no other text:
{
  "concept": "",
  "level": "",
  "scores": {"R1": 0, "R2": 0, "R3": 0, "R4": 0, "R5": 0, "R6": 0},
  "errors": [ {"rule": "R1", "quote": "exact words from the explanation", "problem": "", "fix": ""} ],
  "verdict": "PASS or REVISE"
}
Scores are 1-5. verdict is REVISE if any score is below 4 or R1 has any error. Quote the exact text for every error. If there are no errors, return an empty list.
```

Message sent to the skill in a new chat (the explainer's answer pasted in full):

```
CONCEPT: {CONCEPT}
LEVEL: {LEVEL}
EXPLANATION:
{PASTE THE EXPLAINER OUTPUT}
```

## What happens with the verdict
The verdict (PASS or REVISE), the scores and the quoted errors go with the explainer's answer. In a real app, a script would run P1 then P2 and show the answer with its verdict. Gemini skills can't be chained, so in this prototype the two steps are run by hand in two chats. The explainer is not
run again. This "generate → review" chain (P1's output is P2's input) is the **prompt chaining** part of the design.

**Important:** the reviewer is an AI and can be wrong. During testing, team members checked outputs for technical accuracy.
