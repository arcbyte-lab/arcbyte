---
title: A forced password change has no way back but Log out
idea: tasko
lens: intelligence
kind: decision
status: adopted
source: claude-opus-5.5 (claude-code)
evidence: none
created: 2026-12-03
updated: 2026-12-03
inputs: ["./0007-server-rules-settled-in-the-api-review.md", "./0027-v2-is-every-frame-on-frames-v2.md", "../hacker/v2-plan-builds-ground-up.md"]
tags: [artifact, decision]
---

## Decision
When a user must change their password (`must_change_password`, enforced
by the API since v2-A4), the app shows the change-password page **with no
way back**: no back pill, no Cancel and no nav bar, and a **Log out** link
under "Update password". A change enters the app. The owner chose this in
chat on 2026-12-03, while v2-B7 was built.

From Account, the page stays as drawn in `account ! change-password-page`:
the "‹ MY ACCOUNT" back pill, the nav bar, Cancel and Update password.

## Context
Frames v.2 draws only the page reached from Account. The login gate
(v2-B6) needs a version for a user who may not go anywhere else yet, and
0027 says the frames win unless a decision says otherwise; nothing drew
this case.

## What each lens said
- **Hound:** not consulted.
- **Hipster:** the same page, so a new user meets the look they will see
  later in Account; only the ways out change.
- **Hacker:** the server already refuses every other route with
  `password_change_required`, so a way back would lead to errors.
- **Hustler:** not consulted.

## Options rejected
- **Draw a separate frame first:** the page is the same; only its exits
  differ.
- **Keep Cancel, landing on login:** the same as Log out, under a less
  honest name.

## How we will know we were wrong
- New users get stuck on the page and ask how to leave, or log out and
  cannot log back in because they never learned their new password.

---
Part of [Tasko](../README.md)
