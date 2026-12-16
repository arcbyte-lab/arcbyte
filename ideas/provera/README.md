---
title: Provera
idea: provera
stage: idea
lens: intelligence
kind: brief
status: draft
source: claude-opus-5.5 (claude-code)
evidence: weak
created: 2026-12-16
updated: 2026-12-16
tags: [anchor]
---

# Provera

> The anchor note. The only note here that must stay current. Evidence is
> `weak`: the pain is the owner's own, as an in-house engineer. Everything else
> here is a hypothesis from one conversation, not research.

## Stage
`stage: idea` — thinking only, no code yet. It becomes a `project` the day a
repository is started: change the field, add a `repo:` line, and write the
decision that says why.

## One line
A lightweight online test that shows whether a software engineering intern can
work with AI *and* leave work someone else can maintain.

Owner's first pitch (2026-12-16), wider than the bet below: "a lightweight,
high-concurrency online coding & psychometric assessment platform that tracks
candidate progress in real time, runs automated evaluations, and surfaces
AI-generated competency insights for recruiters."

## The problem
The owner is an in-house software engineer. He maintains interns' work after
their internship ends. Today he cannot tell, before hiring, whether an intern
will take ownership and hand over work he can maintain.

AI changed the job. Interns no longer need to write code from a blank page; they
need to read it, catch AI mistakes, and explain what they ship. Most coding
tests still try to block AI, so they test a habit nobody has on the job.

## Current bet
Allow AI, and measure judgment and handover instead of blocking it. The one
must-have is **a result the recruiter trusts enough to act on**.

MVP must-haves:
1. **Link-based test.** No accounts, no setup.
2. **Small starter codebase** to read and extend, with 2–3 planted bugs in
   AI-looking code.
3. **Browser editor, AI allowed.**
4. **Process log** of prompts, edits and test runs.
5. **Automated grading** with hidden tests.
6. **Handover note** as a required final step: done, not done, risks, how to run.
7. **Explain-your-work questions**, 2–3 about their own submission.
8. **Cold-read check.** An AI reviewer tries a small change using only their
   code and note. This is the handover score.
9. **One-page report** for the recruiter, every claim pointing to evidence.

Out of the MVP, and when to add it:

| Feature | Add when |
|---|---|
| Psychometrics | A customer asks *and* the legal side is clear |
| Real-time tracking dashboard | Recruiters ask to watch live |
| High concurrency | Mass hiring (campus drives) is a real customer need |
| Day-later follow-up bug report | The core test works |
| Reverse handover (fix someone else's mess) | The core test works |
| End-of-internship exit check | Hiring use works; this is the second use |
| Accounts, ATS integrations, task library | More than ~10 customers |

Limit: ownership shows over weeks. A one-hour test only catches signals
(honesty about gaps, going past "done", "I chose" over "the AI did").

## Status by lens
- **Hound:** not started — only the owner's own pain so far
- **Hipster:** started, a sample recruiter report to test with recruiters
- **Hacker:** not started
- **Hustler:** not started — HackerRank, Codility, SHL and TestGorilla are the
  known names, not yet torn down

## Next question to answer
Would 3–5 recruiters or engineering leads (the owner included) advance or reject
an intern based on a one-page Provera report, even a fake one?

## Artifacts
- [The report leads with a verdict and its evidence](./hipster/report-leads-with-a-verdict-and-evidence.md) — hipster wireframe, the sample one-page report

## Decisions
- none yet
