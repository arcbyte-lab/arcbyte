---
title: v2 plan — build Tasko v2 ground up, a shared foundation first, then each feature data → logic → presentation
idea: tasko
lens: hacker
kind: spec
status: draft
source: claude-opus-5.5 (claude-code)
evidence: none
created: 2026-12-03
updated: 2026-12-03
inputs: ["../decisions/0027-v2-is-every-frame-on-frames-v2.md", "./build-ticket-conventions.md", "./v2-frames-build-phases.md", "../assets/tasko-figcraft.figcraft"]
tags: [artifact]
---

## Question
In what order should Tasko v2 (the app and the API) be built, so that every
ticket starts on a floor that is already done?

## Short answer
- Build like a tower: a **foundation phase** first (models and rules,
  API client and auth, seed data with every variant, theme and shared
  widgets, navigation), then **one feature at a time**, each built
  data → logic → presentation.
- Every ticket has a `v2-A<n>` (API) or `v2-B<n>` (app) ID and a
  **Needs:** line. A ticket is picked up only when everything it needs is
  merged (and deployed, for API tickets).
- Only v2 counts. The current code and the old tickets are reference
  only: whether to keep, reshape or rewrite each part is decided in a
  stock-take after this plan is reviewed.

## Detail

Agreed with the owner in chat on 2026-12-03, after B44 was built on a data
floor that did not exist yet (A19, A29, A23 still open).

### Rules
1. **Scope:** every frame on Frames v.2 (0027) plus decisions 0001–0035,
   in the app and in the API. Nothing v1.
2. **IDs:** fresh numbering, `v2-A1…` and `v2-B1…`. The kind follows the
   number, as in the [conventions](./build-ticket-conventions.md):
   `v2-A7-SA`, `v2-B12-HL`.
3. **Kinds stay** (SA, DM, HB, HL, AS), with one change: when a screen is
   new in v2, its build and its assembly are **one ticket**, kind `NS`
   (new screen). Use `NS` only then; HB + AS stay split for a restyle.
4. **Needs:** every ticket lists the IDs it stands on. The same links are
   set as GitHub "blocked by" links.
5. **Pickup check:** before starting, every ticket in **Needs** is merged;
   an API one is also deployed. If not, stop and say which one is missing.
6. **Order inside a phase:** data, then logic, then presentation. A
   phase's demo uses real API data, not the fake.
7. **Seed variants are one file:** `seed/variants.json` in Tasko-API. The
   API's seed script fills staging from it, and an export script copies it
   into Tasko-Flutter's test fixtures, so both sides read the same cases.
8. **Done when** the ticket's own check passes, by floor:
   - data: rule and route tests, and the seed loads every variant the
     ticket added;
   - logic: state tests, one per state the ticket names;
   - presentation: a widget test for each variant the screen draws, run on
     the exported fixtures.
   `flutter analyze`, `flutter test` and the API tests pass as before.
9. **Each feature adds its own variants.** A feature's first ticket (its
   data step) adds every case its screens draw. A finding made later, on
   either side, is a small PR to `variants.json`; then staging is seeded
   again and the export runs. Example: the calendar ring needs days that
   mix overdue, open, review and done tasks.

### Foundation phase
Foundation tickets are not features, so they carry a floor instead of a
handler kind.

| ID | Floor | What | Needs |
|---|---|---|---|
| v2-A1-DM | data | **Domain model v2**: one note listing every entity, field, status and rule that v2 uses (frames + 0001–0035), and which of them the API lacks today | — |
| v2-A2-DM | data | **Seed base**: `seed/variants.json` with the shared cases: users and roles, divisions and projects, each task status for each role, long names, empty lists. Features add their own cases (rule 9) | A1 |
| v2-A3-SA | data | **Schema and migrations** for the gaps A1 found | A1 |
| v2-A4-SA | data | **Auth**: login, logout, `GET /me` with the avatar, token expiry, **changing the password**, and the must-change-password gate | A3 |
| v2-A5-SA | data | **Seed script and export**: fills staging from `variants.json`, and copies it into Tasko-Flutter's fixtures | A2, A3 |
| v2-B1-DM | data | **App models and rules** in Dart, matching A1, with unit tests | A1 |
| v2-B2-DM | data | **Fake API** that reads the exported fixtures, for tests | A5, B1 |
| v2-B3-SA | data | **HTTP client and session**: token storage, every route A1 needs that exists, 401 → login | B1, A4 |
| v2-B4 | presentation | **Theme**: dark and light tokens from FigCraft, System follows the phone | — |
| v2-B5 | presentation | **Shared widgets**: back pill, round button, chips, badges, avatar, checkbox, skeleton, retry, sheet frame. Each one rendered against A2's variants in a test | B4, B2 |
| v2-B6 | logic | **Navigation**: the five-tab nav bar, a route per tab, pages pushed over it, the login gate (a must-change-password user goes to the change-password page first) | B3, B5 |
| v2-B7-NS | presentation | **Login** (`auth ! login`) and the **change-password page** (`account ! change-password-page`) | B3, B5 |

Demo at the end: log in to staging, move between the five tabs in both
themes, and see seeded data counted on each tab.

### Feature phases
Each feature becomes its own ticket note, written just before its turn,
with the tickets in data → logic → presentation order. This table only
fixes the order and what each feature stands on.

| # | Feature | Frames | Stands on |
|---|---|---|---|
| F1 | Home and My Workbench | `home ! *`, `home ! my-workbench` | foundation |
| F2 | Account and appearance: edit name, email and avatar (`PATCH /me`) | `account ! *` | foundation |
| F3 | Projects: create, info, edit, team, clone, cancel (0029) | `home ! *-project-*`, `home ! project-on-hold ! *` | F1 |
| F4 | Create task | `home ! create-task-sheet ! *`, `overlay ! create-menu` | F3 |
| F5 | Task detail, sub-tasks and proofs (0028, 0030) | `home ! task-detail ! *` | F4 |
| F6 | Discussion, text only (0035) | `discussion ! *` | F5 |
| F7 | Media and the image viewer (0026) | `media ! *` | F5 (proof files) |
| F8 | Recurring (0024, 0031) | `recurring ! *` | F5 |

Account comes second because real users need it early. Changing the
password moved into the foundation (v2-A4, v2-B6, v2-B7), because the login
gate has to send a must-change-password user somewhere (owner, 2026-12-03).
Projects come before creating tasks, because a team needs a project to put
tasks in (owner, 2026-12-03).

Notifications (the bell) go with F1. There is no activity log (0034).

### After this plan
A **stock-take**: go through Tasko-Flutter and Tasko-API floor by floor and
mark each part keep, reshape or rewrite against the tickets above. Only
then decide whether the old code becomes a reference beside a rewrite.
Done: see the [stock-take](./v2-stock-take-reshape-not-rewrite.md). The old
A and B issues were closed on 2026-12-03, and
[v2-frames-build-phases](./v2-frames-build-phases.md) stays as reference.

## What would change my mind
- If the stock-take finds that most of the foundation already exists and
  holds, the foundation phase shrinks to filling its gaps.
- If `variants.json` grows too big to read, split it per feature.

## Open questions
- None. The owner settled `NS`, where the variants live and the feature
  order on 2026-12-03.

---
Part of [Tasko](../README.md)
