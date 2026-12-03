---
title: Notifications open as a sheet from the bell, drawn from the old activity sheet; a row opens what it is about
idea: tasko
lens: intelligence
kind: decision
status: adopted
source: claude-opus-5.5 (claude-code)
evidence: none
created: 2026-12-03
updated: 2026-12-03
inputs: ["./0034-the-mobile-app-shows-no-activity-log.md", "./0027-v2-is-every-frame-on-frames-v2.md", "../hacker/v2-f1-home-and-workbench-tickets.md", "../assets/tasko-figcraft.figcraft"]
tags: [artifact, decision]
---

## Decision
The owner chose all three in chat on 2026-12-03, settling F1's open
questions:

1. **The bell opens a notifications sheet over Home**, drawn like the old
   activity sheet: rows grouped TODAY, YESTERDAY and by date; each row the
   actor's avatar, the sentence and the time; "Load more" at the end.
   Unread rows are marked. The old sheet's place chips are not kept.
2. **The frame `home ! activity-log-sheet` becomes the notifications
   frame** (`home ! notifications-sheet`): titled NOTIFICATIONS, with an
   unread mark. There is no activity log frame left, so Frames v.2 and
   0034 agree again (0027).
3. **A row opens what it is about:** a task notification opens that task's
   detail; "added you to a project" opens Home on that project's chip.
   Opening a row marks it read.

## Context
0034 kept notifications and dropped the activity log, but Frames v.2 drew
no notifications page, while an unused activity sheet sat there. The
notifications screen was still v1.

## What each lens said
- **Hound:** not consulted.
- **Hipster:** the activity sheet already has the look a feed of "what
  happened to me" needs; reusing it keeps one pattern.
- **Hacker:** notifications already store their `taskId` or `projectId`;
  `GET /notifications` only has to send them.
- **Hustler:** not consulted.

## Options rejected
- **Draw a new notifications page:** the sheet already fits.
- **Keep the v1 screen for now:** v1 is what the plan is removing.
- **Rows that only read:** a notification is a pointer; not following it
  makes the user search.

## How we will know we were wrong
- People expect the place chips of the old sheet to filter notifications,
  or want a full page they can keep open.

---
Part of [Tasko](../README.md)
