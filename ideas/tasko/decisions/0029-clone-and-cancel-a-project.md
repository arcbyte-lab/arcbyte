---
title: Cloning a project copies its live tasks fresh with no dates; only the owner cancels, which freezes it and takes it off home
idea: tasko
lens: intelligence
kind: decision
status: draft
source: claude-opus-5.5 (claude-code)
evidence: none
created: 2026-12-01
updated: 2026-12-01
inputs: ["./0010-adding-a-project-member-needs-no-invitation.md", "./0023-a-project-has-exactly-one-owner-who-hands-it-over-to-leave.md", "./0027-v2-is-every-frame-on-frames-v2.md", "../assets/tasko-figcraft.figcraft"]
tags: [artifact, decision]
---

## Decision
The owner chose each rule in chat on 2026-12-01.

**Clone** (`home ! project-on-hold ! clone-project-sheet` and its variants)
- **Who:** division leads, the same people who may create a project (0010).
  The person who clones it becomes the owner of the new project (0023).
- **Which tasks:** every task that is not archived, with its sub-tasks under
  their parent. Archived tasks and their sub-tasks are skipped.
- **Fresh start:** every copy starts as `waiting`, with no proofs, reviews,
  comments, extension requests, attachments or activity.
- **Due dates:** cleared on every copied task. The clone's own due date is
  whatever the sheet's calendar sets, if anything.
- **Copy mode** (the three options in the sheet):
  - *Tasks only:* the new project has only the cloner as owner, and tasks are
    unassigned.
  - *Tasks and team:* project members and their roles are copied, except that
    the cloner is the owner. Tasks are unassigned.
  - *Tasks, team and assignees:* as above, plus each task keeps its assignee
    and reviewer, as long as that person is still a member.
- **Name:** defaults to "<name> (copy)". The description can be edited in
  the sheet.

**Cancel** (`home ! project-on-hold ! cancel-project-sheet`)
- **Who:** the owner only (0023).
- **Effect:** `projects.status = cancelled`. Open tasks keep their status,
  frozen.
- **Read-only:** members can still read everything, but nobody can change a
  status, edit, submit a proof, comment or add a task. The server enforces
  this.
- **Where it shows:** it leaves the home tab strip, the calendar, the
  workbench counts and "my tasks". Its folders and discussions stay
  reachable, read-only, from Media and Discussion.
- **Undo:** not in the mobile app. A cancelled project is reopened from the
  web app, through Tasko-API (`POST /projects/:id/reopen`, owner only, back to
  `in_progress`). The mobile app does not call it.

## Context
Frames v.2 draws clone and cancel in the project actions menu. Neither one
had a rule, so A22 and A23 were blocked. The cancel sheet's own wording
("moves to Cancelled with 18 tasks still open. The team keeps read access")
set the base for cancel.

## What each lens said
- **Hound:** not consulted.
- **Hipster:** the sheets fix the three copy modes and the cancel wording.
- **Hacker:** `projects.status` already allows `cancelled`. Clone is one
  transaction: the project row, then the members, then the tasks (parents
  before sub-tasks, so `parent_id` can be remapped). Read-only means one
  guard: "project not cancelled" on every write route that touches a task
  or a project.
- **Hustler:** not consulted.

## Options rejected
- **Copy due dates or shift them:** the owner wants dates set again by hand.
- **Keep statuses:** a clone is a new run, not a copy of progress.
- **A greyed tab for cancelled projects:** it clutters home.
- **Reopen in mobile:** it stays a web-app job.

## How we will know we were wrong
- People clone and then spend a long time re-entering due dates. If so,
  shifting dates with the project's due date becomes worth adding.
- An owner leaves before cancelling a dead project, and nobody else can
  cancel it.

---
Part of [Tasko](../README.md)
