---
name: error-correction-drill
description: >-
  Run a fast 5-minute spoken error-correction drill using the user's real mistakes
  from their latest 6-Minute Podcast speaking session (no Italian translation, just
  instant syntax transformation aloud). Activate whenever the user asks to do the
  drill after a session.
---

# Spoken Error-Correction Drill (Post-Podcast)

After the user finishes a 6-Minute Podcast speaking session (and optionally logs it with `log-speaking-session`), run a fast **5-minute spoken drill** to turn passive awareness into automatic accuracy.

## Rules
1. **No Italian translation.** Do NOT give Italian prompts to translate (the user already does that on Anki).
2. **Pull 5 real broken sentences** directly from the user's **most recent session** mistakes (or latest `sessions/*.md` file if no transcript is pasted). Combine 2–3 recurring mistakes per sentence (subject-verb agreement, `-s`, uncountables, prepositions, verb patterns, conditionals).
3. **One challenge at a time (Voice-first):**
   - Present sentence #1 in its broken form and ask the user to say it **cleanly and naturally aloud**.
   - Keep feedback ultra-short (1 sentence). If they miss a slip, point out *only* the slip and have them repeat the full clean sentence once.
   - Move straight to #2, #3, #4, #5.
4. **Targets to prioritize:**
   - 3rd-person singular `-s` & uncountables (`there is a lot of evidence/feedback`, `it takes`).
   - Prepositions & verb patterns (`explain to me`, `choose reading`, `help me improve`, `tell him`, `be required to`).
   - Conditionals & past tenses (`I'd choose`, `I had to`, `it helped`).
   - Natural contractions (`I'll`, `I'd`, `couldn't`).
   - Question word order (`Why can't I...?`, `Where did we leave off?`).
5. **Wrap-up:** After sentence #5, give a 1-line score (e.g., `4/5 clean on first/second try`) and stop.
