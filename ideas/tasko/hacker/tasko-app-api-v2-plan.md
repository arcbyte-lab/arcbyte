---
title: tasko-app serves tasko-go's API at /api/v2
idea: tasko
lens: hacker
kind: spec
status: draft
source: claude-opus-5.5 (claude-code)
evidence: none
created: 2026-12-16
updated: 2026-12-16
inputs: ["./tasko-go-migration-plan.md", "./v2-drive-files-tickets.md", "./build-ticket-conventions.md", "../decisions/0019-archiving-a-task-reuses-cancelled-date-and-media-files-live-in-r2.md", "../decisions/0024-recurring-tasks-run-on-a-schedule.md", "../decisions/0040-a-task-is-reviewed-by-its-creator-or-the-managers-of-its-place.md", "../decisions/0041-pause-and-start-a-recurring-task-from-its-menu.md", "../decisions/0042-proofs-and-discussion-files-live-in-google-drive.md"]
tags: [artifact]
---

## Question
How does tasko-app (the Laravel web app) serve the same API as tasko-go, so
tasko-flutter can run against either one by changing `API_URL`?

## Short answer
- **A new `/api/v2` in tasko-app** that answers every route tasko-flutter
  (`v.2`) calls, with tasko-go's paths, status codes and JSON. The old
  `/api/v1` stays as it is. **tasko-go's rules win** inside `/api/v2`.
- **tasko-app's login stays:** Sanctum tokens, NIK as the login name,
  tasko-app's active and super-admin checks. Its schema stays, except for
  **additive migrations** (new columns only) where a v2 feature has nowhere
  to live.
- **A runnable contract check** in tasko-go makes its own data through the
  API and runs the same requests against either server. tasko-go is the
  reference. Each tasko-app ticket is done when its part of the check passes.

## Detail

### Owner's calls (2026-12-16, in chat)
1. A new `/api/v2`, not a rewrite of `/api/v1`.
2. Keep tasko-app's authentication.
3. When tasko-app's rules (`docs/for-developers/aturan-domain.md`) and the
   Tasko decisions disagree, the Tasko decisions (tasko-go) win in `/api/v2`.
4. Additive migrations are allowed.
5. A task with several assignees shows its first assignee.
6. The check script makes its own data.

### Where the two stand today
tasko-go's schema is a fork of tasko-app's (by way of tasko-cloudflare): the
same tables, Sanctum's `personal_access_tokens`, Laravel's `notifications`.
tasko-app's `/api/v1` (`app/Domains/Mobile`) was built for the v1 app. It
covers about 26 of the ~52 calls the v2 app makes, in v1 shapes. It is
missing: `PATCH /me`, `/me/password`, `PUT /me/avatar`, sub-task edit and
delete, proof upload, archive, comments with files, Discussion, project
get/edit/clone/cancel, all of Recurring (v1 has `repeating`/`series`), and
Media. v1 has no rules of its own: it calls the web controllers.
`/api/v2` can't do that wherever the rules differ.

### Mapping tasko-app's schema to the v2 API
| v2 (tasko-go) | tasko-app | How |
|---|---|---|
| `tasks.assignee_id` | `task_assignees` pivot | Read: the first assignee (lowest pivot id). Write: replace all assignees with the one sent |
| status `waiting/in_progress/review/done` | adds `completed`, `on_hold`, `cancelled` | `completed`↔`done`; `cancelled` = archived (0019); `on_hold` is sent as `waiting` |
| project status `planning/in_progress/completed/cancelled/archived` | `pending/active/in_progress/inactive/completed/cancelled/archived` + `on_hold_at` | a mapping table, settled in v2-A44 |
| `discussion_reads.last_read_at` | `task_discussion_reads.last_read_comment_id` | read: the time of that comment; write: the latest comment's id |
| `proofs.kind` | none (rejected proofs are soft-deleted) | from the task's `required_proof_type` |
| photo on `users.avatar` | `users.avatar` = a preset key | **new column** `users.photo` |
| schedule `Ended`, `paused_at`, `ends_on`, `ends_after`, `run_count` | `Active/Paused` only | **new columns**; Ended is stored as `ended_at`, with `status` kept at `Paused` so the web never runs it |

The web app ignores the new columns.

### Things the web shares with v2, so v2 writes them the web's way
- **Notifications and the activity log** are the same tables. v2 picks the
  recipients by tasko-go's rules, but writes the rows in tasko-app's format
  (its notification classes), so the web's bell and log can read them.
- **Recurring tasks are created by tasko-app's scheduler**
  (`RunRecurringTasks`). It is the only runner in tasko-app. v2-A50 teaches it
  to respect the end conditions.
- **Drive:** both keep files in Drive. v2 uploads follow 0042 (private,
  served through `/media/files/:id`).

### The contract check
`go run . contract -base <url> -lead <login>:<pw> -member <login>:<pw>
-division <id>`, in tasko-go. It needs one division where `lead` is an admin
and `member` is a member: both seeds have that. Everything else it creates
through the API, F1 to F8 in order: a project and its members, tasks and
sub-tasks, status moves, a proof, a review, comments with files, Discussion,
Media, a schedule with pause, start and stop. For each request it checks
the status code and the JSON's keys and types, not the values. It exits
non-zero on the first difference. tasko-go must pass it first.

### Tickets
API tickets in tasko-app, apart from A43, which is in tasko-go. IDs carry on
from v2-A41. The kinds follow [build ticket conventions](./build-ticket-conventions.md).

| ID | What | Needs |
|---|---|---|
| v2-A42-SA | **Foundation.** `app/Domains/MobileV2`, `/api/v2`; login with tasko-app's auth; logout; `GET /me`; `GET /`; tasko-go's error shapes and date format; Pest test harness | — |
| v2-A43-SA | **Contract check** in tasko-go, green against tasko-go | — |
| v2-A44-SA | **Additive migrations and the mappings** above, with their tests | v2-A42 |
| v2-A45-SA | **Me and users:** `PATCH /me`, `/me/password`, `PUT /me/avatar`, `/users` | v2-A44 |
| v2-A46-SA | **Tabs, Home, notifications (F1)** | v2-A44 |
| v2-A47-SA | **Projects (F3):** create, get, edit, cancel, clone, members | v2-A46 |
| v2-A48-SA | **Tasks and detail (F4, F5):** create (0040), edit, status, sub-tasks, detail, archive, reviews, deadline requests, proof upload | v2-A47 |
| v2-A49-SA | **Discussion, comments with files, Media (F6, F7)**, `/media/files/:id` | v2-A48 |
| v2-A50-SA | **Recurring (F8):** schedule routes; the scheduler respects ends and Ended | v2-A48 |
| v2-A51-SA | **Cutover check:** the contract check green against both; the F1–F8 demos on the emulator with `API_URL` at tasko-app; `docs/for-developers/mobile-api.md` gets a v2 section | v2-A43, v2-A45, v2-A49, v2-A50 |

Each tasko-app ticket is done when its part of the contract check passes
against tasko-app. No Flutter tickets, unless open question 1 needs one.

## What would change my mind
- If the web's rules and v2's rules clash on the same rows in ways people
  notice (the app allows what the web refuses), "tasko-go rules win" needs a
  decision note per clash.
- If the contract check can't cover a behaviour that matters (the cron, the
  Drive folders), that part gets a manual demo step in v2-A51.

## Open questions
1. **Login screen label.** The app says "Email", but tasko-app logs in by
   NIK. Does the app need a label change (a Flutter ticket), or is it fine?
2. **Forced password change.** v1 sends people to the web to change it.
   v2 has `/me/password`. Can v2 accounts change it in the app?
3. **Ticket home.** tasko-app is in Scuto-Software-House, with a `dev` →
   `main` flow, Conventional Commits, Indonesian docs and no arcbyte issue
   templates. Are the v2-A42+ issues filed there, and in whose style?
4. **Seeing a v2 upload on the web.** tasko-app shares its Drive files with
   anyone who has the link. v2 files are private (0042). Can the web show a
   file that v2 uploaded?
5. **Run rules.** tasko-go's `runDue` date steps vs tasko-app's scheduler:
   compare in v2-A50. Where they differ, does the scheduler change (it
   changes the web's schedules too)?

Question 4 is settled in [0043](../decisions/0043-where-the-app-and-the-web-differ-in-tasko-app.md):
app files are shared like the web's. 0043 also lists every place the app
and the web now behave differently.

---
Part of [Tasko](../README.md)
