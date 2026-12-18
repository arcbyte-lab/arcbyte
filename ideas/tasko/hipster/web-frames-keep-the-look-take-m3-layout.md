---
title: Tasko v2 web frames, checkpoint
idea: tasko
lens: hipster
kind: spec
status: draft
source: claude-opus-5.5 (claude-code)
evidence: none
created: 2026-12-18
updated: 2026-12-18
inputs: ["../assets/tasko-figcraft.figcraft", "../decisions/0025-design-work-moves-from-pen-dev-to-figcraft.md"]
tags: [artifact]
---

## Question
How do the v2 mobile frames become a responsive web design, and how far is it?

## Short answer
- Keep Tasko's look. Take only Material 3's layout and behavior (owner,
  2026-12-18).
- Home, Workbench and Recurring are drawn at 1440 and 840: 12 frames.
- Discussion, Media, Account, Login, then the overlays and states are left.

## Detail

Everything is in [tasko-figcraft](../assets/tasko-figcraft.figcraft), page
"Frames v.2 (Web)". That page now holds only web frames; the 75 mobile
frames they come from are on "Frames v.2 (Mobile)". Dark theme only for now.

**Sizes**

| Width | Navigation | Content |
|---|---|---|
| under 600 | bottom bar | the mobile design, without the phone's status bar |
| 600–839 | slim rail | one pane (a rule, not drawn) |
| 840 | slim rail | two panes |
| 1440, drawn first | rail with labels | two panes, wider |

**How mobile maps to web**

| Mobile | Web |
|---|---|
| A list, then its detail page | list on the left, detail pane on the right |
| Home's calendar | beside the list; an open task takes its place and it folds to a week strip |
| Home's My Workbench card | floats at the bottom of the list, also with a task open ([how it opens](./workbench-card-grows-into-its-page.md)) |
| Create and edit sheets | dialogs |
| Date, assignee, priority, proof sheets | popovers |
| Team, project info, notifications | side sheets |
| Press and hold | right-click, plus a "⋯" button on hover and focus |

Home comes first in the rail and Account last. Create is a button in the rail.
Workbench keeps Home highlighted, because it opens from Home.

**The task row** has two layouts
([0044](../decisions/0044-a-task-row-starts-with-its-state-not-its-person.md)).

| Width | Layout | Order |
|---|---|---|
| 1440 | one line, in columns | priority, title, project and ID, status, due, who |
| 840, and mobile | state first, two lines | status icon, title, priority, project and ID, due, who |

An overdue task shows only a red date, since its group says "Overdue". The
status icon is not a checkbox: waiting is a dashed ring. On hover it names its
status. The compared variants are on the page "Explore ! task row".

**Drawn**, named `web ! <width> ! <screen> ! <state>`

| Screen | States |
|---|---|
| Home | `default`, `task-open` |
| Workbench | `default`, `task-open` |
| Recurring | `default`, `detail-open` |

The owner approved the Home pilot. Workbench and Recurring are not reviewed yet.

**Shared parts** on "Components v.2": `web ! nav-rail`, `nav-item`,
`task-row ! columns`, `schedule-row`, `button ! icon`, `dialog`, `popover`,
`side-sheet`, `detail-empty`. New icons: `lucide ! x`, `lucide ! maximize-2`.
New variable: `surface/hover`. Shared
with mobile: `task-row ! state-first`, `task-row ! status-mark`,
`task-row ! priority-bars`. The existing menus are reused as they are.

**Next, in order**

1. Discussion and Media (proposed, not approved yet).
2. Account and Login.
3. Overlays and states, mostly at 1440: a paused schedule, one occurrence,
   edit, and every sheet above.
4. A check of spacing, contrast and consistency against mobile.

## Open questions
- White text on `action/primary` is 3.7:1, below the 4.5:1 target. It comes
  from the mobile theme. Change it, or accept it?
- Does the web need a light theme drawn, or is dark enough as on mobile?

Part of [Tasko](../README.md)
