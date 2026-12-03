---
title: v2 F3 tickets — Projects, data → logic → presentation
idea: tasko
lens: hacker
kind: spec
status: draft
source: claude-opus-5.5 (claude-code)
evidence: none
created: 2026-12-03
updated: 2026-12-03
inputs: ["./v2-plan-builds-ground-up.md", "./v2-stock-take-reshape-not-rewrite.md", "../decisions/0010-adding-a-project-member-needs-no-invitation.md", "../decisions/0023-a-project-has-exactly-one-owner-who-hands-it-over-to-leave.md", "../decisions/0029-clone-and-cancel-a-project.md", "../decisions/0039-photos-show-where-set-email-change-signs-out-one-division.md", "../assets/tasko-figcraft.figcraft"]
tags: [artifact]
---

## Question
Which tickets build feature **F3, Projects** (create, info, edit, team,
clone, cancel), in what order, on F1?

## Short answer
- Nine tickets: four data (project variants; one owner and members at
  create; edit and info; clone and cancel), three logic (create; the
  project menu with info and edit; the team), and two presentation (the
  create, edit and team sheets; the menu, info, clone and cancel sheets).
- The server is mostly there. It creates projects and manages members, but
  it still allows several owners, which
  [0023](../decisions/0023-a-project-has-exactly-one-owner-who-hands-it-over-to-leave.md)
  rules out. It has no route to edit, summarise, clone or cancel a
  project, and it doesn't yet keep a cancelled project read-only
  ([0029](../decisions/0029-clone-and-cancel-a-project.md)).
- The app has an old new-project sheet and members screen. The stock-take
  marks both for rewriting to the v2 sheets. The long press on a project
  chip and its menu already exist (B40).
- The owner settled four calls on 2026-12-03 (see
  [Open questions](#open-questions)). Who sees each menu action follows
  0010 and 0029. Status changes stay on the web for now. A project's due
  date has no time. Info's progress counts top-level tasks that aren't
  archived.

## Detail

Frames (FigCraft, Frames v.2, 19 of them):
- **Create:** `home ! create-project-sheet`, its `! calendar-clicked !
  due-date-picker-sheet`, `! user-clicked ! members-sheet` and
  `... ! role-menu`. Opened from the create menu's "New Project"
  (`home ! scrolled-down ! new-project-selected`).
- **The project menu** (a long press on a project chip; `project-on-hold`
  in the frame names means the chip being held, not a project status):
  `home ! project-on-hold ! actions-menu` with Open info, Open team,
  Duplicate project, Edit project and Cancel project.
- **Info:** `home ! project-on-hold ! info-sheet ! (dirty)`.
- **Team:** `home ! project-on-hold ! team-sheet ! owner`, `! plain-member`
  (with Leave project), `! add-member`, and `! owner ! role-menu`.
- **Edit:** `home ! edit-project-sheet`, its due-date picker and
  `! user-clicked ! team-sheet`.
- **Duplicate:** `home ! project-on-hold ! clone-project-sheet` and its two
  copy-mode variants.
- **Cancel:** `home ! project-on-hold ! cancel-project-sheet`.

Not in F3: the create *task* sheet (F4), and opening a cancelled
project's folders and discussions read-only (F6, F7).

Demo: as Ana (a tech admin), create a project with a due date and two
members. It shows on Home's chips. Long-press it: open info, add Gita in
the team, hand ownership to Citra (Ana becomes Member), and edit the
description. As Citra, duplicate it with tasks and team. Then cancel the
copy: it leaves Home, and a task in it can no longer be changed.

### Data

| ID | What | Needs |
|---|---|---|
| v2-A11-DM | **Project variants** (rule 9) in `seed/variants.json`: a project with tasks in every status for Info's counts, some archived, and sub-tasks under a parent, for Duplicate. An owner, a PIC who is a division lead, a member and a viewer in it, for the team sheet's variants and the menu by role; Mira stays out of it, so her home and F1's tests don't change (Mira is already owner of tasko-web and member of tasko-app; Dimas is the viewer). Users outside every project, for Add member. Staging is seeded again and the fixture exported | v2-A5 |
| v2-A12-SA | **One owner, and members at create** (0023, 0010). Making someone owner is a handover in one transaction: they become `owner` and the old owner becomes `member`. The owner can't leave or change their own role. A partial unique index keeps one owner per project. `POST /projects` takes optional `members: [{userId, role}]`, so the create sheet saves in one call. `role: owner` there is refused, because the creator is the owner | v2-A11 |
| v2-A13-SA | **Edit and info.** `PATCH /projects/:id` changes `name`, `description` and `dueDate` (a date, no time). `GET /projects/:id` answers Info: name, status, description, due date, division, owner, person-in-charge, member count, and counts by status of top-level tasks that aren't archived (sub-tasks don't count, as on Home). The owner and a PIC may edit (owner, 2026-12-03) | v2-A11 |
| v2-A14-SA | **Duplicate and cancel** (0029). `POST /projects/:id/clone` takes `{name, description, dueDate, copy: tasks \| team \| assignees}`. It copies every task that isn't archived, with its sub-tasks, each as `waiting` with no due date. It is for division leads, and the cloner becomes owner. `POST /projects/:id/cancel` is owner only. **Every write to a cancelled project's tasks is refused** (status, edit, proof, comment, new task). `POST /projects/:id/reopen` is owner only and for the web; the app doesn't call it | v2-A11, v2-A12 |

### Logic

| ID | What | Needs |
|---|---|---|
| v2-B16-HL | **Create a project.** "New Project" in the create menu shows for division leads only (0010). A `CreateProjectCubit` holds the name, the description, a due date (no time), and the picked members with their roles; the creator is shown as Owner, locked (0023). Done creates in one call; the new project's chip is selected on Home. A failure keeps the sheet and toasts | v2-A12, v2-B2 |
| v2-B17-HL | **The project menu, Info and Edit.** A long press on a project chip opens the menu with only the actions the viewer may take (owner, 2026-12-03): Open info and Open team for every member, Edit project for the owner and a PIC, Duplicate project for division leads, Cancel project for the owner. A viewer sees only Info and Team. Open info loads `GET /projects/:id`. Edit project changes the name, description and due date, and Home's chip shows the new name. Duplicate and Cancel call their routes: a copy is selected on Home; a cancelled project leaves Home (A7) | v2-A13, v2-A14, v2-B16 |
| v2-B18-HL | **The team.** The team sheet lists members with their division and role. An owner or PIC adds members (search, from any division, starting as Member), changes roles and removes members. Picking Owner hands ownership over, and the viewer becomes Member. The owner's own row is locked. Anyone else may Leave project, and the project leaves their Home | v2-A12, v2-B17 |

### Presentation

| ID | What | Needs |
|---|---|---|
| v2-B19-NS | **Create, edit and team sheets, drawn and built.** `create-project-sheet`, the due-date picker without the Time row (a project's due date is a date, owner 2026-12-03), `members-sheet` and its `role-menu`; `edit-project-sheet`; the team sheet in its `owner`, `plain-member` and `add-member` variants, and the owner's role menu with "Hands over ownership. You become Member." Widget tests per variant in dark and light: empty, filled, a long name, the locked owner row, saving and failure. The old new-project sheet and members screen are deleted | v2-B16, v2-B18 |
| v2-B20-NS | **The menu, Info, Duplicate and Cancel sheets, drawn and built.** The actions menu as the owner, as a PIC and as a viewer. `info-sheet`: status pill, description, progress ("12 of 30 tasks · 40%", top-level tasks that aren't archived) and the counts by status, due date and days left, division, owner and PIC, member count. `clone-project-sheet` with its three copy modes. `cancel-project-sheet` with the count of open tasks. Widget tests per variant in dark and light | v2-B17 |

When the last of these merges, projects can be created and run from the
app, and the old v1 project screens are gone.

## What would change my mind
- If the create and edit sheets share most of their parts, B19 could split
  into create and edit, so each PR stays reviewable.
- If enforcing read-only on a cancelled project touches more routes than
  expected, it becomes its own data ticket after A14.

## Open questions
Settled by the owner on 2026-12-03 ("yes to all"), as proposed:

1. ~~**Who sees each action in the project menu**~~: Open info and Open
   team for every member; Edit project for the owner and a PIC, who
   already manage the team (0010); Duplicate project for division leads
   (0029); Cancel project for the owner (0029). A viewer sees only Info
   and Team.
2. ~~**How a project changes status**~~: not in F3. No frame draws it;
   status changes come from the web for now and get their own frames
   later.
3. ~~**No time on a project's due date**~~: the project sheets use the
   due-date picker without its Time row, since `projects.due_date` is a
   date.
4. ~~**What Info's progress counts**~~: top-level tasks that aren't
   archived. Sub-tasks don't count, as on Home; "Done" is the share of
   those that are done.

---
Part of [Tasko](../README.md)
