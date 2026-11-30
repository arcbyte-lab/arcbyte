---
title: Design work moves from pen.dev to FigCraft; pencil-new.pen is frozen
idea: tasko
lens: intelligence
kind: decision
status: draft
source: claude-opus-5.5 (claude-code)
evidence: weak
created: 2026-11-30
updated: 2026-11-30
inputs: ["../assets/tasko-figcraft.figcraft", "../../../archive/tasko/assets/pencil-new.pen", "../hipster/hifi-mockup-tickets-for-pen-dev.md", "../hipster/lofi-mockup-tickets-for-pen-dev.md"]
tags: [artifact, decision]
---

## Decision
Tasko's screens are drawn in **FigCraft** from now on. pen.dev is no
longer used.

- **`assets/tasko-figcraft.figcraft` is the design file.** New frames and
  edits go there.
- **`pencil-new.pen` is frozen.** Nobody edits it. It stays in the
  repo as the record of the lofi and hifi rows drawn before the move
  (rule 5: never delete). On 2026-11-30 the owner said "i dont need it
  anymore", so it moved to
  [`archive/tasko/assets/pencil-new.pen`](../../../archive/tasko/assets/pencil-new.pen).
  Notes that name `pencil-new.pen` mean that archived file.
- **The specs still hold.** The H0 tokens, H1 components and every
  ticket in [hifi-mockup-tickets-for-pen-dev.md](../hipster/hifi-mockup-tickets-for-pen-dev.md)
  and [lofi-mockup-tickets-for-pen-dev.md](../hipster/lofi-mockup-tickets-for-pen-dev.md)
  describe what to draw. Only the tool changed. Frame names
  (`hifi / …`) stay the same.
- **Snapshots** in `assets/hi-fi snapshoots/` come from FigCraft's
  export when exporting resumes (it has been paused since 2026-11-04).
- **Existing notes are not rewritten.** Notes that say "pen.dev" or
  `pencil-new.pen` describe what was true when they were written. A note
  that is edited for another reason updates its wording then.

## Context
On 2026-11-30 the owner said: "don't use pen.dev anymore". The move had
already started: commit c5f7df3 (2026-11-24) added the pen → FigCraft
migration exports (`assets/svg-export`, `assets/png-export`,
`tasko-import.json`) that built `tasko-figcraft.figcraft`, and
[0023](./0023-a-project-has-exactly-one-owner-who-hands-it-over-to-leave.md)
already draws its member picker in the FigCraft file.

## What each lens said
- **Hound:** no user input.
- **Hipster:** same look, new canvas. The pending redraws, such as H5 and
  H8 for [0024](./0024-recurring-tasks-run-on-a-schedule.md), are done in
  FigCraft.
- **Hacker:** FigCraft is driven through its MCP server (`.mcp.json`,
  the app on port 9222). pen.dev's MCP tools are no longer used.
- **Hustler:** not consulted.

## Options rejected
- **Keep both tools in sync.** Twice the work, and the two files would
  drift.
- **Rename the ticket notes now** (drop "for-pen-dev"). It breaks links
  across many notes for a name-only gain. Do it if the name starts to
  mislead.

## How we will know we were wrong
- FigCraft can't draw something the specs need, and a frame has to go
  back to pen.dev.
- `tasko-figcraft.figcraft` is missing frames that only exist in
  `pencil-new.pen`. Then the migration isn't finished.

## Open questions
- Did the migration bring every lofi and hifi frame across, or only hifi?

---
Part of [Tasko](../README.md)
