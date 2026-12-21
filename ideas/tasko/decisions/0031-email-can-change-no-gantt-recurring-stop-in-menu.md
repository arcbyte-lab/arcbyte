---
title: Email can be changed; no Gantt in v2; a recurring task is stopped from its "…" menu
idea: tasko
lens: intelligence
kind: decision
status: draft
source: claude-opus-5.5 (claude-code)
evidence: none
created: 2026-12-01
updated: 2026-12-01
inputs: ["./0024-recurring-tasks-run-on-a-schedule.md", "./0027-v2-is-every-frame-on-frames-v2.md", "../hacker/v2-frames-build-phases.md", "../assets/tasko-figcraft.figcraft"]
tags: [artifact, decision]
---

> **Partly superseded** on 2026-12-21 by [0045](./0045-sign-in-is-by-nik-and-an-email-change-no-longer-signs-you-out.md): email is no longer the login; sign-in is by NIK. The rest still holds.

## Decision
The owner settled three leftovers from the v2 issues in chat on 2026-12-01:

- **Email can be changed** from Edit profile. It is also the login, so it
  must be unique among users (A27, Tasko-API #67).
- **No Gantt in v2.** "Open Gantt" is removed from `project ! actions-menu`
  in FigCraft, so the menu reads Open info, Open team, Duplicate project,
  Edit project, Cancel project.
- **Stop recurring goes in the recurring detail's "…" menu**, above Delete
  (`recurring ! detail ! more-menu`, updated in FigCraft). It ends the
  schedule as 0024 says: open occurrences stay as one-off tasks, and the
  schedule stays listed as Ended. Ticket B66-HL.

## Context
These three came up while writing the phase 5–7 issues. The email field
was drawn but not ruled on. The Gantt item had no screen behind it. 0024
allowed stopping a schedule, but no frame showed a way to do it.

## What each lens said
- **Hound:** not consulted.
- **Hipster:** the recurring menu is a detached copy of `more ! menu`, so
  the task detail's menu keeps a single Archive item (0030).
- **Hacker:** a changed email needs only the unique check; tokens are not
  tied to the email.
- **Hustler:** not consulted.

## Options rejected
- **Email set by the admin only:** the frame draws it as editable.
- **Drawing a Gantt screen now:** it isn't needed for v2.
- **Stop as a toolbar button:** the toolbar already holds pause, edit and
  more.

## How we will know we were wrong
- People lock themselves out after a typo in their new email.
- Leads stop schedules by mistake. If so, add a confirm sheet.

---
Part of [Tasko](../README.md)
