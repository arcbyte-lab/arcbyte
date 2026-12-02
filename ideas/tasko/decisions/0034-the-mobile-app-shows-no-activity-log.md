---
title: The mobile app shows no activity log; it keeps notifications only
idea: tasko
lens: intelligence
kind: decision
status: adopted
source: claude-opus-5.5 (claude-code)
evidence: none
created: 2026-12-02
updated: 2026-12-02
inputs: ["./0014-activity-logs-for-task-project-division-and-user.md", "./0027-v2-is-every-frame-on-frames-v2.md", "../hacker/v2-frames-build-phases.md"]
tags: [artifact, decision]
---

## Decision
In v2 the mobile app has **no activity log** screen: not for a task, a
project, a division or a user. It shows **notifications only**. The server
still writes every team action to `activity_logs` and still serves the four
logs from [0014](./0014-activity-logs-for-task-project-division-and-user.md);
any other client (the web app, an admin tool) may read them through the API.

This amends 0014 for the mobile app only. 0014's rules on what is logged
and who may read each log stand.

## Context
The v2 home (B41) dropped the v1 toolbar and account menu, which held the
entry points to the division, project and "my activity" logs. Frames v.2
draw no entry point to `home ! activity-log-sheet`. Asked where it should
open from, the owner answered in chat on 2026-12-02: "there is no activity
log anymore. On Tasko-Flutter it shows only notification, not activity log.
It is stored in the database. It can be accessed via the API. But now, it
doesn't show on this mobile app."

## What each lens said
- **Hound:** no user input.
- **Hipster:** notifications already tell a person what concerns them; a
  log is a lead's audit tool and fits a bigger screen.
- **Hacker:** nothing changes on the server. The app drops its activity
  screens and the task detail's History button; the v2 task detail (B48)
  is built without one.
- **Hustler:** not consulted.

## Options rejected
- **Keep the log on the project actions menu or task detail.** The frames
  draw neither, and the owner chose notifications only.
- **Stop writing the log.** Other clients may still need it.

## How we will know we were wrong
Leads ask on the phone who changed a task or a project, and notifications
can't answer it.

---
Part of [Tasko](../README.md)
