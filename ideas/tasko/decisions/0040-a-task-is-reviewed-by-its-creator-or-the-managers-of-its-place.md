---
title: A task that needs proof is reviewed by its creator or the managers of where it lives; the first decision counts
idea: tasko
lens: intelligence
kind: decision
status: draft
source: claude-opus-5.5 (claude-code)
evidence: none
created: 2026-12-04
updated: 2026-12-04
inputs: ["./0036-a-task-that-needs-proof-has-one-named-reviewer.md", "./0004-checkbox-goes-to-review-only-when-needed.md", "./0023-a-project-has-exactly-one-owner-who-hands-it-over-to-leave.md", "./0024-recurring-tasks-run-on-a-schedule.md", "../hacker/v2-f4-create-task-tickets.md"]
tags: [artifact, decision]
---

## Decision
The owner chose this in chat on 2026-12-04, while settling F4's open
questions. It **replaces [0036](./0036-a-task-that-needs-proof-has-one-named-reviewer.md)**:
a task no longer has one named reviewer.

- **Who reviews** a task that needs proof (0004 still holds: review happens
  only when the task has a proof rule):
  - **A project task:** its creator, the project's person-in-charge, or the
    project's owner.
  - **A division task:** its creator, or the division's admins and
    supervisors.
- **The first decision counts.** Anyone in that group may approve or
  reject. No reviewer is named on the task, and there is nothing to pick on
  create or in edit.
- **Self-review is allowed.** A reviewer may approve a task they are
  assigned, as 0036 allowed.
- **Membership decides.** Someone who leaves the project or division stops
  reviewing its tasks, the creator too (as 0002 and 0007 count members).
- **A recurring occurrence** is created by its schedule's creator (0024), so
  that person reviews it, with the division's leads.

## Context
F4's ticket note asked three questions about reviewers: how to pick one on
create when no frame draws a picker, and who reviews in a project with no
person-in-charge. The owner answered with a rule instead of a person:
"let task reviews by task creator or management level base on their
context. if it project's task, let PIC or project's owner do the review. if
it division's task, let manager or supervisor do the review." Asked
whether to keep one named reviewer, the owner chose "first decision wins",
and allowed self-review.

## What each lens said
- **Hound:** no user input.
- **Hipster:** the frames draw no reviewer picker on create, which this
  fits. Task detail's reviewer chip and REVIEWER sheet (F5) no longer pick
  a person; F5 decides how to show who can review.
- **Hacker:** close to what Tasko-API does today (`reviewersOf`: a
  project's PIC or its creator; a division's admins and supervisors). Two
  changes: the project's **owner** instead of its creator (ownership moves
  by handover, 0023), and the **task's creator** in both. `tasks.reviewer_id`
  (added for 0036 in v2-A3) goes unused; the seed's `reviewer` field and
  Duplicate's copying of it (0029) go with it.
- **Hustler:** not consulted.

## Options rejected
- **One named reviewer (0036).** The owner chose a group: whoever runs the
  place, plus the person who asked for the work.
- **Every reviewer must approve.** Slower, and the owner chose "first
  decision wins".

## How we will know we were wrong
- Two reviewers decide the same task at once and the team argues about
  which counts. Then the server should refuse a second decision with a
  clear message.
- Reviews stall because everyone assumes someone else will do it. Then a
  named reviewer (0036) comes back, as a default the group can override.

---
Part of [Tasko](../README.md)
