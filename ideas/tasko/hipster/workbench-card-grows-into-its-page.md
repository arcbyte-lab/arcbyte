---
title: The My Workbench card grows into its page
idea: tasko
lens: hipster
kind: spec
status: draft
source: claude-opus-5.5 (claude-code)
evidence: none
created: 2026-12-18
updated: 2026-12-18
inputs: ["../assets/tasko-figcraft.figcraft", "./web-frames-keep-the-look-take-m3-layout.md", "../hacker/v2-f1-home-and-workbench-tickets.md"]
tags: [artifact]
---

## Question
How does Home's My Workbench card open, on mobile and on web?

## Short answer
- With a **container transform**: the card itself grows until it is the page
  (owner, 2026-12-18).
- The card and the page are the same black (`surface/pure`). That is what
  says "this is the same thing, opened".
- On web the rail stays. The card fills everything to its right.

## Detail

The card stands for everything on the user's workbench: what they do, what
they create, what others give them. So opening it is not a trip to another
page.

**Where it sits.** It floats over the bottom of Home's task list, on mobile
and on web (owner, 2026-12-18). On web it is centered on the list, never over
the detail pane, and it stays when a task is open. It is 392 px wide at 1440
and as wide as the list at 840, with a thin border to lift it off the grey.
The list ends with enough space to scroll its last row clear of the card.

**Opening**

1. The card's edges grow to the page's edges and its corners go square. It
   stays black the whole way. Home dims behind it.
2. The four counts never disappear. They move from the card to the top of
   the page.
3. The card's small title fades out and the page's large title fades in,
   with the search, chips and tasks.

| | Duration | Easing |
|---|---|---|
| Open | 400 ms | cubic-bezier(0.2, 0, 0, 1) |
| Close | 300 ms | the same |

**Closing** is the same in reverse. "‹ HOME", the phone's back gesture and
the browser's back button all do it.

**Special cases**

| When | Then |
|---|---|
| The card is gone, because it shows only when there is work ([F1](../hacker/v2-f1-home-and-workbench-tickets.md)) | fade back to Home |
| Workbench opened from a link or a refresh | no animation, it is just there |
| The device asks for reduced motion | a simple fade |

**Colors on web.** The Workbench page is `surface/pure`, so the rail gets a
thin line on its right side. The detail pane is `surface/base` with a thin
border, to stand out from the black.

**Prototype.** Page "Motion v.2" in
[tasko-figcraft](../assets/tasko-figcraft.figcraft), one flow each for 1440,
840 and mobile. Its frames are copies, arranged so that FigCraft can animate
them. The design itself stays in "Frames v.2 (Mobile)" and "Frames v.2 (Web)".
The prototype shows opening and "‹ HOME" only, not the special cases.

## Open questions
- Are 400 and 300 ms right on a real phone? They are a first guess.

Part of [Tasko](../README.md)
