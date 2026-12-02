---
title: Sub-tasks follow the full task flow in the normal task detail; the parent waits for all of them
idea: tasko
lens: intelligence
kind: decision
status: draft
source: claude-opus-5.5 (claude-code)
evidence: none
created: 2026-12-01
updated: 2026-12-01
inputs: ["./0007-server-rules-settled-in-the-api-review.md", "./0004-checkbox-goes-to-review-only-when-needed.md", "./0022-a-task-is-moved-on-in-task-detail-not-by-a-list-checkbox.md", "./0027-v2-is-every-frame-on-frames-v2.md", "../assets/tasko-figcraft.figcraft"]
tags: [artifact, decision]
---

## Decision
A sub-task is a full task, one level deep (0007), and it follows the full
task flow. The owner chose each rule in chat on 2026-12-01:

- **Flow.** A sub-task has its own status, proof and review, with the same
  rules as any task.
- **Where.** Tapping a sub-task row opens the normal task detail for that
  sub-task, without a sub-tasks section. No new screen is drawn, so this
  stays within 0027.
- **Checkbox on the row.** It is a shortcut. When the sub-task needs no
  proof and no review, ticking it marks it done and unticking moves it back
  to waiting. When it needs either one, the box is disabled and the
  sub-task moves on in its own detail. This keeps the 0004 rule inside the
  parent's detail; 0022 removed the checkbox from the list only.
- **Add, edit, delete.** The parent's editors (its creator, assignee and
  reviewer, per 0007) may add a sub-task, change its title and assignee, and
  delete it. In the frames: "+ Add sub-task" with an assignee pill; swipe left
  for edit and delete.
- **Tick.** The sub-task's own assignee and the parent's editors may tick it.
- **Parent gate.** The parent cannot move to review or done while any
  sub-task is open. Its "Submit proof" and "Mark done" stay disabled, and the
  bar shows "n of m" done. The server enforces this rule too, not only the
  app.

## Context
Frames v.2 draws sub-tasks in task detail
(`home ! task-detail ! sub-task ! add`, `… ! actions`, `… ! add ! assignee-sheet`).
The API can only create them (`POST /tasks/:id/subtasks`). Edit, tick,
delete and the gate had no rule, so the A19 ticket was blocked.

## What each lens said
- **Hound:** not consulted.
- **Hipster:** the frame shows a checklist row. Under the full flow, that row
  becomes a summary that opens the detail.
- **Hacker:** sub-tasks are already full `tasks` rows (`parent_id`), so the
  full flow needs no new columns. The gate is one check in the status route.
  Personal sub-tasks follow the personal status set (`todo`, `in_progress`,
  `done`).
- **Hustler:** not consulted.

## Options rejected
- **Checklist only (tick goes straight to done):** too weak for sub-tasks
  that need proof.
- **A separate sub-task screen:** it isn't drawn; the task detail already
  covers it.
- **Warn, or no gate:** the owner wants the parent to wait.

## How we will know we were wrong
- People make sub-tasks with proof or review and then ask why the box is
  greyed out.
- Parents get stuck because one sub-task's reviewer is slow.

---
Part of [Tasko](../README.md)
