---
title: Build ticket conventions — domain-model, handler and assembler tickets
idea: tasko
lens: hacker
kind: spec
status: draft
source: claude-opus-5.5 (claude-code)
evidence: none
created: 2026-12-01
updated: 2026-12-01
inputs: []
tags: [artifact]
---

## Question
How should a build ticket be shaped, so each one has one clear job?

## Short answer
- Every build ticket is one of three kinds: **domain-model** (data and rules), **handler** (behaviour) or **assembler** (the screen).
- Handler tickets split in two: a **build** ticket turns data into UI; a **listener** ticket turns one user action into a change. One listener ticket per action.
- Each kind names the next kind's inputs, so any tap on screen traces back to the data rule behind it.

## Detail

Worked out with the owner in chat from a hand sketch: domain-model feeds the
handler, the handler feeds the assembler, the assembler gives the screen, and
user actions on the screen go back through the handler.

```
DM  (data + rules)  ──►  HB / HL  (behaviour)  ──►  AS  (screen)
"Handlers need"          Effect / Rebuilds on        Build + Listeners lists
```

### Numbering

The kind goes inside the existing A (API) and B (Flutter) numbering, after
the number: `A19-SA`, `B30-HB`, `B31-HL`, `B32-AS`.

| Prefix | Kind |
|---|---|
| `SA` | domain-model change to the schema and API |
| `DM` | domain-model written as its own note (no schema or API change) |
| `HB` | handler: build |
| `HL` | handler: listener |
| `AS` | assembler |

### Domain-model tickets (SA / DM)

A domain-model ticket that changes the schema and API is `SA`. One that
lives as its own note is `DM`. Both use the shape below.

**Why.** Data choices are the most expensive to change later. A wrong field
spreads into every handler, screen and stored row. The ticket also gives the
other tickets shared words, and its rules can be tested with no UI.

**When.** Just in time, not all up front. Write one when the next feature
brings something the model cannot hold yet: a new noun, a new field, a new
rule or a new lifecycle. A hifi frame showing data the model lacks is the
usual trigger. It comes before the handler tickets that use it.

**Shape.** Data and rules only. No screens, no taps.

```
Axx-SA  Task: due date

Why             Task detail and list frames show a due date (H13 …)
Adds            Task.dueDate: date, optional
Rules           - dueDate ≥ createdAt
                - clearing it is allowed
Lifecycle       none (overdue is derived: dueDate < today && status ≠ done)
Relations       —
Handlers need   setDueDate(task, date), clearDueDate(task)
Out of scope    reminders, time of day
Done when       rules hold in tests; existing tasks load with no due date
```

### Handler tickets

**Why.** A frame shows one moment. A handler ticket says what happens over
time: which states exist and what each tap does. It forces out the states a
frame skips (empty, loading, error, no permission). Its logic is testable
without pixels.

**UI-only state lives here.** State that never reaches the data (a menu
open, a tab selected, a sheet expanded) belongs to handler tickets, not
domain-model tickets. The build ticket lists it under **States** and the
assembler wires its control. It gets no listener ticket of its own unless it
has real logic: it is remembered, it depends on other state, it is a gesture,
or it guards something ("can't switch tab while editing").

**When.** After the domain-model ticket it calls. Before or alongside the
assembler ticket that wires it in. The trigger is a frame that shows a state
or an action with no handler yet.

**Build ticket (HB): one per screen or section, every state.** A build
function turns data into UI. It runs on a user interaction or on a change
from the data provider. It reads data; it never writes it.

```
Bxx-HB  Task list: build

Reads       tasks (filtered by project), currentUser
States      loading   → skeleton rows
            empty     → empty state (frame …)
            populated → rows grouped by status (frame …)
            error     → retry banner
Rebuilds on task added/changed/removed, filter changed
Derived     overdue = dueDate < today && status ≠ done
Done when   each state renders from fixture data
```

**Listener ticket (HL): one per user action.** A listener function handles a
user interaction that changes the app or the data.

```
Bxx-HL  Task row: mark done

Trigger     tap checkbox on a task row
Guard       user can edit the task
Effect      Task.setStatus(done)          ← from Axx-SA "Handlers need"
Feedback    row moves to Done group; undo toast 5s
Failure     revert + error toast
Done when   status persists; undo restores the previous status
```

### Assembler tickets (AS)

**Why.** Model and handlers are tested apart; the assembler is where they meet
the hifi frame and become a screen you can demo. Layout, spacing and theme are
checked here against the frame, apart from logic. It is also the one place
that owns route, entry points and back behaviour.

**When.** Once the hifi frame is settled. It lands last in its chain but can
be written in parallel, since it only points at other tickets by ID. One per
screen, or per large reusable section (a sheet, a panel).

**Shape.** Mostly references.

```
Bxx-AS  Task list screen

Frame       H13 / Task list (+ empty, error variants)
Route       /project/:id/tasks   entry: project tab, deep link
Layout      app bar · filter chips · grouped list · FAB
Components  TaskRow, StatusGroupHeader, EmptyState (existing); new: none
Build       Bxx-HB Task list: build
Listeners   Bxx-HL mark done · Byy-HL open task · Bzz-HL add task
Data        tasks provider (project-scoped)
Done when   matches the frame in every build state;
            every listed listener fires from its control;
            back returns to the project
```

The examples are illustrations, not real tickets.

## Open questions
- `SA` and `DM` are placeholder letters picked by Claude; the owner may rename them.

---
Part of [Tasko](../README.md)
