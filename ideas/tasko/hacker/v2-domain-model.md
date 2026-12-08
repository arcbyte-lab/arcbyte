---
title: v2 domain model (v2-A1) — every entity, field, status and rule Tasko v2 uses, and what the API lacks
idea: tasko
lens: hacker
kind: data-model
status: draft
source: claude-opus-5.5 (claude-code)
evidence: strong
created: 2026-12-03
updated: 2026-12-03
inputs: ["./v2-plan-builds-ground-up.md", "./v2-stock-take-reshape-not-rewrite.md", "../decisions/0004-checkbox-goes-to-review-only-when-needed.md", "../decisions/0007-server-rules-settled-in-the-api-review.md", "../decisions/0019-archiving-a-task-reuses-cancelled-date-and-media-files-live-in-r2.md", "../decisions/0023-a-project-has-exactly-one-owner-who-hands-it-over-to-leave.md", "../decisions/0024-recurring-tasks-run-on-a-schedule.md", "../decisions/0028-sub-tasks-follow-the-full-task-flow.md", "../decisions/0029-clone-and-cancel-a-project.md", "../decisions/0030-v2-keeps-archive-and-proofs-can-be-files.md", "../decisions/0036-a-task-that-needs-proof-has-one-named-reviewer.md"]
tags: [artifact]
---

## Question
What data and rules does Tasko v2 need, and which of them does Tasko-API
(`v.2`, 2026-12-03) not hold yet? This is ticket **v2-A1-DM** of the
[v2 plan](./v2-plan-builds-ground-up.md).

## Short answer
- 14 entities. Most already exist in the API's tables; the gaps are a
  task's **reviewer** (0036), a proof's **kind and file** (0030), the
  **recurring schedule** table (0024), and project **edit, clone and
  cancel** (0029).
- The rules below are the ones every floor must follow; each points to the
  decision that set it.
- **Gaps** feed v2-A3 (schema) and the feature tickets; the app's models
  (v2-B1) copy this note, not the old `models.dart`.

## Detail

Column names are the API's (`migrations/` on `v.2`). **Gap** marks what v2
needs and the API does not hold.

### Entities

| Entity | Fields v2 uses | Statuses | Gap |
|---|---|---|---|
| **User** | name, email (unique, editable, 0031), password, `must_change_password`, `is_active`, avatar | — | `PATCH /me`, change password (F2) |
| **Division** | prefix (task code), name | — | — |
| **Division member** | user, division, `role_type` | admin, supervisor (the **leads**), member, viewer | — |
| **Project** | name, description, due date, division, creator, status | planning, in_progress, completed, **cancelled**, archived | edit, summary, clone, cancel, reopen routes (F3) |
| **Project member** | user, project, role | **one** owner (0023), person-in-charge, member, viewer | — |
| **Task** (team) | code, division, project?, creator, assignee?, **reviewer?**, name, description, priority 1–4, due date, start / review / completed dates, `cancelled_date` (= archived, 0019), proof rule, `parent_id`, `recurring_task_id` | waiting, in_progress, review, done | **`reviewer_id`** (0036); proof rule is free text today, needs None/Image/File/Link (0030) |
| **Personal task** | owner, parent?, title, note, priority, due date, `completed_at` | todo, in_progress, done | — |
| **Proof** (a submission) | task, sender, **kind**, link or **R2 file**, size, name, sent at; its review result | — | **kind**, R2 key, upload route (0030, F5) |
| **Review** | task, reviewer, decision, reason (the decline note) | approved, rejected | — |
| **Extension request** | task, requester, current and requested due date, reason, decided by, decision reason | pending, then decided | — |
| **Comment** | task, author, text | — | — (text only, 0035) |
| **Discussion read** | user, task, last read at | — | — |
| **Attachment** (Media file) | task, uploader, R2 file, name, size, mime, width, height | — | — |
| **Notification** | type, data, read at | unread / read | — |
<<<<<<< Updated upstream
| **Recurring task** (schedule) | division, **creator** (the reviewer of its occurrences, 0036), name, note, priority, proof rule, assignee?, frequency, every, weekdays, due time, end (never / on a date / after N), run count, next run, paused at | Active, Paused, Ended | **the whole table** and its job and routes (0024, F8) |
=======
| **Recurring task** (schedule) | division, name, note, priority, proof rule, assignee?, frequency, every, weekdays, due time, end (never / on a date / after N), run count, next run, paused at | Active, Paused, Ended | **the whole table** and its job and routes (0024, F8) |
>>>>>>> Stashed changes

The **activity log** stays in the API only; the app shows none (0034).

### Rules

**Who does what**
- **Leads** are a division's admins and supervisors. They create projects
  (0010), clone projects (0029), and run recurring schedules (0024).
- A project has **exactly one owner**, who hands it over to leave (0023).
  The owner and the person-in-charge edit the project and manage members
  (0010). Members are added directly, no invitation (0010).
- A team task is edited by its **assignee, creator and reviewer**; only the
  creator and the reviewer change the assignee (0007, reviewer per 0036).

**Task flow**
- Start working moves `waiting` → `in_progress` (0008).
- A task **needs review only when it has a proof rule** (0004). Then it has
  **one named reviewer**, picked from the task's members, defaulting to the
<<<<<<< Updated upstream
  project's person-in-charge or the division's first lead by join date; a
  recurring occurrence's reviewer is the schedule's creator; the assignee
  may be the reviewer (0036). Without a proof rule, finishing goes straight to done.
=======
  project's person-in-charge or a division lead; the assignee may be the
  reviewer (0036). Without a proof rule, finishing goes straight to done.
>>>>>>> Stashed changes
- Approve → done; reject → back to in_progress, with the reason (0004).
- A proof is an image, a file or a link (0030). Every submission is kept,
  with its review result.
- **Sub-tasks** are full tasks, one level deep (0007, 0028). The parent
  cannot go to review or done while a sub-task is not done (0028).
- **Archive** sets `cancelled_date`; the task leaves every list; creator
  only (0019, 0030).
- **Extension:** only on an open task, only to a later date, one pending
  at a time (0007).
- **Overdue:** open (waiting or in_progress) and due before today. A task in
  review is not overdue (0004).

**Projects**
- **Cancel:** owner only; the project and its tasks become read-only, and
  it leaves home, the calendar and the counts, but stays in Media and
  Discussion (0029). Reopen is web only.
- **Clone:** leads; three modes; every copy starts waiting with no due date
  (0029).

**Recurring** (0024, 0031)
- A schedule creates one occurrence at a time, on its date, whether the
  last one is done or not. Pause stops it; resume skips missed steps. Stop
  ends it (open occurrences stay); delete removes it and its waiting
  occurrences.

**Views** (the app works these out; no data of their own)
- My tasks: my personal tasks, tasks assigned to me, and tasks waiting for
  my review (0017, 0036). All Tasks: every division and project task I can
  see (0033). Calendar rings and the workbench counts come from due dates
  and statuses.

### Gaps, in plan order

| Gap | Ticket |
|---|---|
| `tasks.reviewer_id`; proof rule as None/Image/File/Link | v2-A3 (schema) |
| `recurring_tasks` table; drop `repeat`, `repeat_ended`, `series_id` | v2-A3 (schema), routes in F8 |
| Proof kind, R2 key | v2-A3 (schema), upload in F5 |
| `PATCH /me`, change password | F2 |
| Project edit, summary, clone, cancel, reopen | F3 |

## What would change my mind
- A frame that shows data no entity above holds.

## Open questions
<<<<<<< Updated upstream
- None. The owner settled both on 2026-12-03 (0036, amended): a recurring
  occurrence is reviewed by the schedule's creator, and a division task's
  default reviewer is its first lead by join date.
=======
- Does a **recurring schedule** carry a reviewer for its occurrences? The
  recurring edit frames show proof and assignee sheets but no reviewer.
- 0036 says "one of its admins or supervisors" for a division task's
  default reviewer: which one, when there are several?
>>>>>>> Stashed changes

---
Part of [Tasko](../README.md)
