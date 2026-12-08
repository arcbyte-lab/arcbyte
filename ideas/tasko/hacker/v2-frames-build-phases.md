---
title: v2 frames build phases — building Frames v.2 of tasko-figcraft with SA, HB, HL and AS tickets
idea: tasko
lens: hacker
kind: spec
status: draft
source: claude-opus-5.5 (claude-code)
evidence: none
created: 2026-12-01
updated: 2026-12-01
inputs: ["./build-ticket-conventions.md", "../assets/tasko-figcraft.figcraft", "./flutter-app-as-built.md", "./tasko-cloudflare-as-built.md", "../decisions/0024-recurring-tasks-run-on-a-schedule.md", "../decisions/0026-tapping-an-image-in-media-opens-an-in-app-viewer.md", "../decisions/0027-v2-is-every-frame-on-frames-v2.md"]
tags: [artifact]
---

## Question
In what order should the app be built to match page **Frames v.2** of
`tasko-figcraft.figcraft`, and which tickets does each phase need under the
[build ticket conventions](./build-ticket-conventions.md)?

## Short answer
- Seven phases. Each one ends with something you can demo. The shell and theme
  come first, because every other screen sits inside them.
- Every phase lists its tickets in convention order: SA/DM, then HB/HL, then
  AS. Numbers continue from A19 and B30.
- Four phases need a decision from the owner before their SA ticket can be
  written. See **Blocking decisions**.

## Detail

### Where we start
All of v1 is built and closed on GitHub except **A5 / B25 Media** (open).
Frames v.2 (75 frames, dark look, `#FE5900` accent) changes three things:
- It **restyles** every existing screen.
- It **swaps the rails for a five-item bottom nav bar**: recurring, media,
  home, discussion and account.
- It **adds features** that have no decision or spec yet: sub-tasks in
  detail, the project info, edit, clone and cancel sheets, the account pages,
  and pausing a recurring task.

Only Media and Discussion v2 are written down (H13, 0026).

The schema already holds most of the data: `projects.due_date` and
`status` with `cancelled`, `recurring_tasks.status` (`Active`/`Paused`),
`tasks.parent_id`, and `users.avatar`. Most of the missing work is routes,
not columns.

### Phase 1: shell, theme, login
Demo: log in, move between the five tabs, and switch between light and dark.

| Ticket | Brief |
|---|---|
| B30-HB | Theme: build dark and light tokens from the FigCraft variables; System follows the phone |
| B31-HL | Appearance: pick System, Dark or Light; save it on the device; applies right away |
| B32-AS | App shell: `nav-bar` replaces the rails; route per tab; account avatar on the right |
| B33-AS | Login v2 (`auth ! login`) |
| B34-AS | Appearance page (`account ! appearence-setting-page`) |

No SA. The theme setting is UI state that stays on the device.

### Phase 2: Media and Discussion v2 (in flight)
Demo: browse folders, open an image and swipe it, then open a chat from the list.

| Ticket | Brief |
|---|---|
| A5-SA | Media folders and files, as already open |
| B25-HB | Media build: project/division chips, folders, files; states: loading, empty, error |
| B35-HL | Open an image in the viewer; swipe; download; "Open task" from the info sheet (0026) |
| B36-AS | Media screens + image viewer + info sheet |
| B37-AS | Discussion v2 restyle: comment rows instead of bubbles; the task name opens the detail |

B26 already built Discussion, so B37 is a restyle with no new listeners.

### Phase 3: Home and My Workbench v2
Demo: home in the v2 look; long-press a project chip to get its actions menu;
the create ring and its menu; pull down to My Workbench.

| Ticket | Brief |
|---|---|
| B38-HB | Home build v2: empty, default and scrolled states; filter strip with all/private/project chips |
| B39-HL | Create ring: tap opens `overlay ! create-menu`; new task / new project |
| B40-HL | Long-press a project chip: open `project ! actions-menu` |
| B41-AS | Home screen v2 (calendar, filter strip, task list, `my-workbench ! stats` strip) |
| B42-AS | My Workbench v2 (`home ! my-workbench`) |
| B43-AS | Create task sheet v2 (private, division and project variants, with their picker sheets) |

The listeners for these pickers (due date, recurring, priority, assignee,
proof) already exist. B43 only wires them in.

### Phase 4: Task detail v2 and sub-tasks
Demo: open a task; follow the status stepper; add, tick and assign sub-tasks.

| Ticket | Brief |
|---|---|
| A19-SA | Sub-task rules per [0028](../decisions/0028-sub-tasks-follow-the-full-task-flow.md). The parent's editors add, edit and delete; the sub-task's assignee and the parent's editors may tick. The server refuses to move the parent to review or done while a sub-task is open. Adds edit and delete for sub-tasks; tick uses the existing status route |
| A29-SA | Proofs as image, file or link per [0030](../decisions/0030-v2-keeps-archive-and-proofs-can-be-files.md): proof rule None/Image/File/Link on a task; upload to R2 by signed URL; detail lists every submission with its review state and decline note |
| B44-HB | Detail build v2: status stepper, sub-task list with an "n of m" count, the gated action button; each row's checkbox is on only when the sub-task needs no proof and no review |
| B45-HL | Add sub-task (title + assignee) |
| B46-HL | Tick or untick a sub-task (only when it needs no proof and no review) |
| B47-HL | Sub-task actions: rename, reassign, delete (swipe left) |
| B65-HL | Tap a sub-task row: open its task detail, without a sub-tasks section |
| B48-AS | Task detail v2 + more menu, edit sheets, submission history, extension and archive confirm (0030) |

Start working, submit proof, review, extension and archive keep their
existing listeners.

### Phase 5: Projects v2
Demo: from the actions menu, open the info sheet, edit the project, clone it
three ways and cancel it.

| Ticket | Brief |
|---|---|
| A20-SA | `PATCH /projects/:id`: name, description, due date. Only the owner and the person in charge may edit (owner, 2026-12-01; the same people who manage members, 0010). Refused on a cancelled project (0029). Viewers read and comment only (0023, amended) |
| A21-SA | `GET /projects/:id/summary`: status, progress (done of total), counts by status, due date and days left, person in charge, members |
| A22-SA | `POST /projects/:id/clone {mode, name, description, dueDate?}` per [0029](../decisions/0029-clone-and-cancel-a-project.md): division leads; tasks that are not archived plus their sub-tasks, reset to waiting, no due dates; the cloner is owner |
| A23-SA | `POST /projects/:id/cancel` per 0029: owner only; status `cancelled`; a read-only guard on every task and project write; cancelled projects left out of tabs, calendar and counts, kept in Media and Discussion |
| A28-SA | `POST /projects/:id/reopen` for the web app (0029): owner only, `cancelled` → `in_progress`; the mobile app does not call it |
| B49-HB | Project info build (`home ! project-on-hold ! info-sheet`) |
| B50-HL | Edit project (+ due-date sheet, team sheet) |
| B51-HL | Clone project |
| B52-HL | Cancel project |
| B53-AS | Project sheets v2: create, edit, info, clone, cancel, team/role menu |

### Phase 6: Recurring v2 (0024)
Demo: the recurring list shows running, paused and ended rows; pause and
resume one; open an occurrence.

| Ticket | Brief |
|---|---|
| A24-SA | Recurring schedule storage per 0024 (adopted, amended 2026-12-01): `recurring_tasks` rows, rule, next date, end, `paused_at`; monthly and yearly days 1–28 only; move off `series_id` |
| A25-SA | Scheduled job: create each occurrence on its date, whether or not the last one is done |
| A26-SA | Routes: list per division and detail with occurrences (any member); create, edit, pause, resume and delete (leads only). Resume skips missed steps |
| B54-HB | Recurring list build: running/paused/ended count line, rows, empty state |
| B55-HB | Recurring detail build: header, next run, occurrences; the paused state |
| B56-HL | Create recurring (`recurring ! create-recurring-sheet`) |
| B57-HL | Edit recurring (rule, priority, assignee, proof sheets) |
| B58-HL | Pause / resume |
| B59-HL | Delete recurring (with confirm) |
| B66-HL | Stop recurring from the "…" menu ([0031](../decisions/0031-email-can-change-no-gantt-recurring-stop-in-menu.md)) |
| B60-AS | Recurring screens: list, detail, edit, and the occurrence detail (+ upcoming) |

### Phase 7: Account
Demo: edit your name and avatar, change your password, log out.

| Ticket | Brief |
|---|---|
| A27-SA | `PATCH /me` (name, avatar) and `POST /me/password` (current + new); clears `must_change_password` |
| B61-HB | Account build: name, role pill, the appearance value |
| B62-HL | Save profile |
| B63-HL | Change password |
| B64-AS | Account main, edit profile and change password pages |

Log out already exists; B64 only wires it in.

### Order
1 → 2 → 3 → 4 → 5 → 6 → 7. Phase 1 comes first because every screen
sits in the shell. Phase 2 is already half done. Phases 4–6 run in the
order people use them most. Phase 7 can move earlier if the
must-change-password flow is needed for real users.

### Blocking decisions
Scope, theme and conflicts are settled by
[0027](../decisions/0027-v2-is-every-frame-on-frames-v2.md): every Frames
v.2 frame is v2, both themes, and the frames win over older notes. Still
needed before their SA tickets:
- ~~**Phase 4:** the sub-task rules (A19).~~ Settled by [0028](../decisions/0028-sub-tasks-follow-the-full-task-flow.md).
- ~~**Phase 5:** clone and cancel.~~ Settled by [0029](../decisions/0029-clone-and-cancel-a-project.md).
- ~~**Phase 6:** 0024 is still draft.~~ Adopted and amended 2026-12-01.

Every phase is now unblocked.

## What would change my mind
- If some Frames v.2 frames turn out to be exploration only (see 0027),
  their tickets drop out.

## Open questions
- None. The owner settled the last two on 2026-12-01: long-press a project chip to open its actions menu (B40); reopen goes through Tasko-API (A28).

---
Part of [Tasko](../README.md)
