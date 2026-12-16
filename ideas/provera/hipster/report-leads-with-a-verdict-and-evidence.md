---
title: The report leads with a verdict and its evidence
idea: provera
lens: hipster
kind: wireframe
status: draft
source: claude-opus-5.5 (claude-code)
evidence: none
created: 2026-12-16
updated: 2026-12-16
inputs: []
url: https://claude.ai/artifact/7haiaumvcB6nsrcqhukY1t
tags: [artifact]
---

## Question
What does the one-page recruiter report look like, so we can show it to
recruiters before building anything?

## Short answer
- A verdict first ("Advance to interview"), then four scores, then the evidence.
- Every strength and concern names its evidence: a log time, a test, an answer.
- It ends with questions to ask in the interview, aimed at the weak spots.

## Detail
A sample page with a fictional candidate and fictional data:
[Provera sample report](https://claude.ai/artifact/7haiaumvcB6nsrcqhukY1t).
It is a private claude.ai artifact; share it from its Share menu before showing
it to anyone. A banner at the top says the data is fictional.

Top to bottom:

1. **Header.** Role, task, date and time used, "AI allowed and used".
2. **Verdict.** Advance / reject / need more, with one line of reason.
3. **Four scores.** Catching AI mistakes, debugging, maintainable handover,
   explaining choices. These map to the MVP must-haves in the anchor note.
4. **Key numbers.** Planted bugs found, hidden tests passing, AI prompts with a
   test run after each, handover items covered.
5. **How they worked.** A timeline of the test: reading, AI chat, test runs,
   and the moment an AI suggestion was rejected. This is the process log made
   visible.
6. **Strengths and concerns.** Each with its evidence underneath.
7. **Handover.** Checklist of the note, one quote from it, and the cold-read
   result.
8. **Ask in the interview.** Three questions pointed at the concerns.

Design: black, white and one vermilion accent. Vermilion marks the verdict, the
top scores and the concerns.

## What would change my mind
- Recruiters skip the evidence and only read the verdict. Then the page is too
  long, and the evidence belongs behind a click.
- Recruiters do not trust a verdict from a machine. Then lead with the evidence
  and drop the verdict.

## Open questions
- Should the verdict be a word (advance / reject) or only scores, leaving the
  call to the recruiter?
- Is "Ask in the interview" the most useful part? If so, it should move up.
- How should the timeline read on a phone, where the labels are hidden?

---
Part of [Provera](../README.md)
