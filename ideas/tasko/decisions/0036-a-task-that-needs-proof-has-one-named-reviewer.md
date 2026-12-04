---
title: A task that needs proof has one named reviewer, picked from its members
idea: tasko
lens: intelligence
kind: decision
status: superseded
source: claude-opus-5.5 (claude-code)
evidence: none
created: 2026-12-03
updated: 2026-12-04
inputs: ["./0004-checkbox-goes-to-review-only-when-needed.md", "./0027-v2-is-every-frame-on-frames-v2.md", "../assets/tasko-figcraft.figcraft"]
tags: [artifact, decision]
---

> **Superseded** on 2026-12-04 by [0040](./0040-a-task-is-reviewed-by-its-creator-or-the-managers-of-its-place.md):
> no named reviewer; a task is reviewed by its creator or the managers of
> where it lives, and the first decision counts.

## Decision
A task that needs proof has **one named reviewer**, and only that person
approves or rejects it. The owner chose this in chat on 2026-12-03. It
amends the "who reviews" part of
[0004](./0004-checkbox-goes-to-review-only-when-needed.md).

- **Who can be picked:** any member of the task's project, or of its
  division when it has no project. The frames' REVIEWER sheet lists every
  member.
- **Default:** a new task's reviewer is filled in from 0004's roles: the
  project's person-in-charge, or for a division task the division's
  **first lead by join date** (the admin or supervisor with the oldest
  `division_members.created_at`). The creator can change it on create or
  in edit.
- **Recurring occurrences:** the reviewer is the person who **created the
  schedule** (`recurring_tasks.creator_id`).
- **Only when proof is needed.** A task without a proof rule has no
  reviewer and shows no reviewer chip. 0004 still holds: review happens
  only when `required_proof_type` is set.
- **Self-review is allowed:** the assignee may also be the reviewer.
- **When the reviewer leaves** the project or division, the reviewer goes
  back to the default.

Amended 2026-12-03: the owner settled the division default and the
recurring reviewer while reviewing v2-A1.

## Context
Frames v.2 draws a "Reviews: Ana" chip on task detail and a REVIEWER sheet
in edit (`home ! task-detail ! edit ! reviewer-sheet`). 0004 had no named
reviewer: anyone in the reviewing roles could decide, first decision wins.
The v2 stock-take found no column, route or decision for it.

## What each lens said
- **Hound:** not consulted.
- **Hipster:** the frames show one person per task, picked from all
  members.
- **Hacker:** one nullable column, `tasks.reviewer_id`; the review route
  checks it instead of the roles; create and edit take it; removing a member
  resets it.
- **Hustler:** not consulted.

## Options rejected
- **Keep 0004's roles and drop the reviewer sheet from the frames:** the
  chip could only say "leads", not a person.
- **A named reviewer with the roles as a fallback when empty:** two answers
  to "who reviews?".

## How we will know we were wrong
- Tasks sit in review because the one named reviewer is away, and people
  ask for a backup reviewer.

---
Part of [Tasko](../README.md)
