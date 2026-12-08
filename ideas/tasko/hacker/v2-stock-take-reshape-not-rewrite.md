---
title: v2 stock-take — the data and logic floors hold; reshape, don't rewrite
idea: tasko
lens: hacker
kind: architecture
status: draft
source: claude-opus-5.5 (claude-code)
evidence: strong
created: 2026-12-03
updated: 2026-12-03
inputs: ["./v2-plan-builds-ground-up.md", "./tasko-cloudflare-as-built.md", "./flutter-app-as-built.md"]
tags: [artifact]
---

## Question
Floor by floor, which parts of Tasko-API and Tasko-Flutter (both on their
`v.2` branch) does the [v2 plan](./v2-plan-builds-ground-up.md) keep,
reshape or rewrite, and do their tests prove they work?

## Short answer
- **Recommendation: reshape, not rewrite.** Both repos have a data and a
  logic floor that the plan can stand on, and tests show they work: API
  218 passed, app 239 passed (2026-12-03).
- The work is in **gaps** (a reviewer on a task, proof kinds, the recurring
  schedule, project edit and cancel, `PATCH /me`), the **seed** (hand-written
  SQL and a hand-written fake, not one variant list), and **v1 leftovers** in
  the app (about 3,000 lines to remove or rewrite).
- **One finding needs a decision:** the frames show a reviewer ("Reviews:
  Ana", `… ! edit ! reviewer-sheet`), but no table, route or decision has one.

## Detail

Read-only, on 2026-12-03. Tasko-API `v.2` with PR #71 (A19) on top;
Tasko-Flutter `v.2` at PR #122. Afterwards the owner had PRs #71, #120
and #121 merged and every old A and B issue closed. Test counts are from runs on that day.

### The bar
A part is **keep** when it matches the plan and tests cover it,
**reshape** when it holds but needs changes or tests, and **rewrite** when it
has to be built again for v2. A part with no tests cannot be keep.

### Tasko-API (Hono, D1) — 218 tests, every route file has a test file

| Part | Plan | Verdict | Why |
|---|---|---|---|
| Auth, `/me`, tokens, passwords | v2-A4 | keep | 14 tests; must-change-password is in the schema |
| Users, divisions, members, projects, tasks, comments, notifications, reviews, deadline requests, attachments | v2-A1/A3 | keep | holds statuses (projects include `cancelled`), `parent_id`, `required_proof_type` |
| Proofs table | F5 | reshape | link only; 0030 needs a kind (image, file, link) and an R2 key |
| Repeat on tasks (`repeat`, `series_id`, `repeat_ended`) | F8 | rewrite | 0024 is a schedule: a `recurring_tasks` table that does not exist yet (`tasks.recurring_task_id` points nowhere) |
| Activity logs | — | keep in the API | the app shows none (0034); no work |
| Routes: tabs, tasks, status, detail, archive, comments, reviews, extensions, notifications, users, project create and members, media, discussions | F1–F7 | keep | covered by their test files |
| Sub-task rules (A19) | F5 | keep | PR #71, merged into `v.2`: edit, delete, tick and the parent gate |
| Missing routes | F2, F3, F5, F8 | build | `PATCH /me` and password; project edit, summary, clone, cancel; proof upload; recurring schedule |
| Seed: `seed.sql`, `cases.sql`, `calendar.sql` | v2-A2, A5 | reshape | hand-written SQL, 4 seed tests; becomes `seed/variants.json` |

### Tasko-Flutter (Bloc) — 239 tests

**Data floor**

| Part | Plan | Verdict | Why |
|---|---|---|---|
| `models.dart` | v2-B1 | reshape | holds; add reviewer, proof kind, schedule; drop activity types |
| `task_rules.dart` | v2-B1 | keep | 29 rule tests |
| `TasksApi` + `HttpTasksApi` | v2-B3 | keep | the client implements the whole interface; 15 tests |
| `FakeTasksApi` (1,380 lines) | v2-B2 | rewrite | hand-written data; must read the exported variants |

**Logic floor**

| Part | Plan | Verdict | Why |
|---|---|---|---|
| Home, create task, discussion, notifications, appearance cubits | F1, F2, F4, F6 | keep | home 13, create task 7 and appearance 3 tests; discussion and notifications through their flow tests |
| Task detail cubit | F5 | reshape | 14 tests; built before its API (A19, A29) |
| Members cubit | F3 | reshape | the team sheet replaces the members screen |
| Repeating and series cubits | F8 | rewrite | built on the old repeat, not 0024 |
| Activity cubit and text | — | remove | 0034; PR #121 removed the screen, the cubit is left |
| `view_options.dart` | — | remove | v2 has no view-options sheet; only home's cubit still reads it |

**Presentation floor**

| Part | Plan | Verdict | Why |
|---|---|---|---|
| Theme (`app_colors`, `app_theme`), shell, nav bar | v2-B4, B6 | keep | v2 tokens from FigCraft; tested |
| Login, appearance, account tab | v2-B7, F2 | keep | v2 frames |
| Home, workbench, calendar, create menu, project menu, create sheet, pickers | F1, F3, F4 | keep | v2 frames; tested on the fake |
| Discussion, media, image viewer | F6, F7 | keep | v2 frames; text only since PR #120 (0035) |
| Task detail page | F5 | keep, finish | B44; the sheets and the more menu are still missing |
| Task row, badges, comment row | v2-B5 | reshape | `TaskCheckbox` still uses v1 colours |
| `task_detail_sheet.dart` (1,296 lines, 48 v1 colour uses) | F5 | remove | v2 page replaces it once F5 lands |
| `reason_sheets`, `notifications_screen` | F5, F1 | reshape | v1 colours |
| `app_palette` and the v1 theme | v2-B4 | remove | v1 only |
| Members screen, new project sheet | F3 | rewrite | v2 draws team, create and edit project sheets |
| Repeating, series and repeat screens | F8 | rewrite | 0024 and the recurring frames |

### What the tests show, and what they don't
- **Strong:** API routes and rules; app rules, cubits and the HTTP client.
- **Weak:** every app widget test runs on the hand-written fake, so a test
  proves a screen draws what the fake holds, not every variant the frames
  draw. The plan's "Done when" bar fixes this once B2 reads the variants.
- **Missing:** no test runs the app against the real API; the owner's
  emulator check is the only end-to-end proof.

## What would change my mind
- If the reviewer decision changes how tasks are reviewed (0004, 0007),
  the review routes move from keep to reshape.
- If the variant-based tests (B2, B5) show many screens break, those
  screens move from keep to reshape.

## Open questions
- ~~**Reviewer:** who reviews a task in v2?~~ Settled by
  [0036](../decisions/0036-a-task-that-needs-proof-has-one-named-reviewer.md):
  one named reviewer, only on tasks that need proof; self-review allowed.
- Settled 2026-12-03: the open PRs were merged as they were, and the old A
  and B issues were closed with a pointer to the plan.

---
Part of [Tasko](../README.md)
