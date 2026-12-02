---
title: v1 and v2 live on their own branches, v.1 and v.2, in Tasko-Flutter and Tasko-API
idea: tasko
lens: intelligence
kind: decision
status: draft
source: claude-opus-5.5 (claude-code)
evidence: none
created: 2026-12-02
updated: 2026-12-02
inputs: ["./0015-github-holds-ticket-status-arcbyte-holds-the-why.md", "./0027-v2-is-every-frame-on-frames-v2.md", "../hacker/v2-frames-build-phases.md"]
tags: [artifact, decision]
---

## Decision
The owner settled this in chat on 2026-12-02. It applies to Tasko-Flutter and
Tasko-API:

- **Two long-lived branches, `v.1` and `v.2`.** Both start from the same
  commit, made after the last v1 work was merged: Tasko-Flutter `7051bed`
  (PR #106) and Tasko-API `562628f` (PR #68).
- **Every v2 ticket PR targets `v.2`**, not the default branch. That covers
  A19–A29 and B25 and B30–B66 in the
  [v2 build phases](../hacker/v2-frames-build-phases.md). The ticket
  branches come off `v.2`.
- **`v.1` is frozen.** It takes fixes to v1 only, and never v2 work.
- **The default branches stay as they are**: `main` in Tasko-Flutter and
  `master` in Tasko-API.
- Everything else in [0015](./0015-github-holds-ticket-status-arcbyte-holds-the-why.md)
  still applies: one branch per issue, and a PR body with `Closes #<n>`.

## Context
v2 restyles every screen and replaces the rails with a nav bar (0027), so
the app is half-changed for weeks while it is built. With its own branch, v1
can still get a fix and ship without waiting on the v2 build.

## What each lens said
- **Hound:** not consulted.
- **Hipster:** not consulted.
- **Hacker:** a v1 fix that v2 also needs is merged into `v.1` first, then
  `v.1` is merged into `v.2`.
- **Hustler:** not consulted.

## Options rejected
- **Building v2 on the default branch:** a v1 fix couldn't ship while the
  build was half done.
- **Feature flags for v2 screens:** every screen changes, so each one would
  need a flag.

## How we will know we were wrong
- `v.1` and `v.2` drift so far apart that merging a v1 fix into `v.2`
  turns into conflict work every time.
- No v1 fix ever lands on `v.1`. If so, the split cost a step and bought
  nothing.

## Open questions
- When v2 is done, is `v.2` merged into the default branch, or does it
  become the default branch?

---
Part of [Tasko](../README.md)
