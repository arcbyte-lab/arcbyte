---
title: Home's chips are All Tasks and one per project; All Tasks is every team task you can see
idea: tasko
lens: intelligence
kind: decision
status: adopted
source: claude-opus-5.5 (claude-code)
evidence: none
created: 2026-12-02
updated: 2026-12-02
inputs: ["./0002-tabs-are-workspaces-then-projects.md", "./0017-a-my-tasks-tab-gathers-the-users-tasks.md", "./0020-my-tasks-moves-to-my-workspace-pulled-down-from-home.md", "./0027-v2-is-every-frame-on-frames-v2.md", "../hacker/v2-frames-build-phases.md", "../assets/tasko-figcraft.figcraft"]
tags: [artifact, decision]
---

## Decision
In v2, Home's filter strip is **All Tasks**, then one chip per **project**.
**All Tasks** is every team task the viewer can see: the tasks of every
division they belong to plus every project they are a member of, whoever
they are assigned to. Divisions get no chip of their own; their tasks are
reached through All Tasks. Private tasks are not on Home; they stay on
My Workbench (`My Tasks`, `Private`, then each project).

## Context
Frames v.2 (`home ! empty`, `home ! default`, `home ! scrolled-down`) draw
the strip as All Tasks plus the projects, with no division and no Private
chip, and 0027 says the frames win. "All Tasks" had no definition. The
owner was offered three readings in chat on 2026-12-02 and chose this one
("a").

## What each lens said
- **Hound:** no user input.
- **Hipster:** one wide view first, then narrow by project, matches how a
  lead scans the day. Dropping the division chips shortens the strip.
- **Hacker:** All Tasks is derived in the app from the tabs it already
  loads (every division and project); no new route. It is the team-wide
  counterpart of My Tasks (0017), which keeps only the viewer's own.
- **Hustler:** not consulted.

## Options rejected
- **All Tasks is only the division tasks** (work outside any project,
  renamed). Clearer split, but the name promises more than it shows.
- **Keep a chip per division after All Tasks.** Nothing hidden, but the
  frames draw none, and the strip grows with every division.

## How we will know we were wrong
People in many projects find All Tasks too long to use and ask for a
division chip back, or a division's own tasks get lost among project work.

---
Part of [Tasko](../README.md)
