---
title: A task row starts with its state, not its person; wide screens use one line in columns
idea: tasko
lens: intelligence
kind: decision
status: draft
source: claude-opus-5.5 (claude-code)
evidence: none
created: 2026-12-18
updated: 2026-12-18
inputs: ["../hipster/web-frames-keep-the-look-take-m3-layout.md", "../hipster/hifi-mockup-tickets-for-pen-dev.md", "../assets/tasko-figcraft.figcraft"]
tags: [artifact, decision]
---

## Decision
The task row on Home and My Workbench changes its order, on mobile and on
web (owner, 2026-12-18).

| Where | Layout | Order |
|---|---|---|
| Mobile, and web at 840 | state first, two lines | status icon, title, priority bars, project and ID, due, who |
| Web at 1440 | one line, in columns | priority bars, title, project and ID, status badge, due, who |

- The title is medium weight. Priority is its bars, without the word.
- An overdue task shows a red date. Its group already says "Overdue".
- The status icons: a dashed ring (waiting), half full (in progress), three
  quarters full (under review), a green check (done). They only show the
  state. There is still no checkbox on the row.

This replaces the row of 2026-11-04 in the
[hifi tickets](../hipster/hifi-mockup-tickets-for-pen-dev.md) (H2).

## Context
The owner felt the row was off. It began with the avatar, the strongest shape
but the same "M" on every row of the sample, and then the ID. Status came
last, and priority started at a different place on each row. Three variants
were drawn beside the old row, on the page "Explore ! task row".

## What each lens said
- **Hound:** no user input.
- **Hipster:** the title leads, and what helps choose a task (state, priority,
  due) lines up from row to row.
- **Hacker:** the app's built `TaskRow` has to change. No ticket exists yet.
- **Hustler:** not consulted.

## Options rejected
- **Words instead of badges and icons.** Nothing to learn, but the words do
  not line up, so it is slower to scan.
- **One layout everywhere.** State first leaves a gap at 1440; the columns
  drop the project, the ID and the person at 840.

## How we will know we were wrong
- People ask what the icons mean. On web, hover names the status; a phone has
  no hover, so there the word may have to come back.
- People tap the status icon and expect it to complete the task.

---
Part of [Tasko](../README.md)
