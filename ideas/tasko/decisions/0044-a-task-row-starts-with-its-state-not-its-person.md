---
title: A task row starts with its state, not its person, at every width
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
web, at every width (owner, 2026-12-18): **status icon, title, priority
bars, project and ID, due, who**, on two lines.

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
- **Hacker:** one row to build. The app's `TaskRow` has to change
  ([tasko-flutter #213](https://github.com/arcbyte-lab/tasko-flutter/issues/213)).
- **Hustler:** not consulted.

## Options rejected
- **Words instead of badges and icons.** Nothing to learn, but the words do
  not line up, so it is slower to scan.
- **One line in columns at 1440**, state first below it. It fills the wide
  row and lines everything up. The owner chose it first and then preferred
  one row everywhere, the same day. The price is a gap in the middle of the
  row at 1440.

## How we will know we were wrong
- People ask what the icons mean. On web, hover names the status; a phone has
  no hover, so there the word may have to come back.
- On a wide screen, people lose the line between a title and its date.
- People tap the status icon and expect it to complete the task.

---
Part of [Tasko](../README.md)
