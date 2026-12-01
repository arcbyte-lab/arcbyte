---
title: v2 is every frame on the Frames v.2 page; the frames win over older notes
idea: tasko
lens: intelligence
kind: decision
status: draft
source: claude-opus-5.5 (claude-code)
evidence: none
created: 2026-12-01
updated: 2026-12-01
inputs: ["../assets/tasko-figcraft.figcraft", "../hacker/v2-frames-build-phases.md", "../hacker/build-ticket-conventions.md"]
tags: [artifact, decision]
---

## Decision
**v2 is everything drawn on the page Frames v.2 of
`tasko-figcraft.figcraft`.** If it is drawn there, it gets built. If it is
not drawn there, it is not part of v2. The page `v1` is frozen as history.

The owner chose this in chat on 2026-12-01:

- **Scope:** every Frames v.2 frame. That means the new look, the bottom nav
  bar, and the new features: sub-tasks in task detail, the project sheets
  (info, edit, clone, cancel), recurring v2 (0024: pause, resume,
  occurrences), the account pages (edit profile, change password,
  appearance), and Discussion. Media is in too, since it is drawn.
- **Theme:** both themes. Appearance offers System, Dark and Light, as
  `account ! appearence-setting-page` shows. Dark is the drawn default.
- **Conflicts:** when a Frames v.2 frame disagrees with an older note or
  decision, the frame wins. The build ticket names the note it overrides,
  and a short decision amends that note before the ticket's PR merges.
  Known cases so far:
  - The `nav-bar` replaces the H13 rails.
  - "My Workbench" replaces "My Workspace" (0020).
  - v2 Discussion uses comment rows instead of bubbles.

## Context
The [v2 build phases](../hacker/v2-frames-build-phases.md) plan had to
guess what "v2" meant. Frames v.2 mixes a restyle with features that no
decision covers yet. Without one boundary, every ticket would have to ask
whether its feature is in or out.

## What each lens said
- **Hound:** not consulted.
- **Hipster:** Frames v.2 is the newest drawing, made in FigCraft per 0025.
- **Hacker:** one boundary keeps the ticket list finite. Rules the frames
  cannot show still need SA tickets: sub-task permissions, clone and cancel
  behaviour, and the 0024 schedule.
- **Hustler:** not consulted.

## Options rejected
- **Restyle only:** this would leave drawn features with no plan.
- **Restyle plus a picked feature list:** the owner picked every feature, so
  this option collapses into the chosen one.
- **Settling each conflict separately:** too slow. The newest drawing is
  the owner's latest intent.

## How we will know we were wrong
- A frame gets built and the owner says "that was only an idea".
- A ticket keeps getting blocked on a frame that has no rule behind it.

If either happens, mark exploratory frames in FigCraft, for example with a
`(draft)` name suffix, and leave them out of v2.

---
Part of [Tasko](../README.md)
