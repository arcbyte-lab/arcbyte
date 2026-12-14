---
title: Moving the API from tasko-cloudflare to tasko-go
idea: tasko
lens: hacker
kind: spec
status: draft
source: claude-opus-5.5 (claude-code)
evidence: none
created: 2026-12-09
updated: 2026-12-14
inputs: ["./tasko-cloudflare-as-built.md", "./v2-plan-builds-ground-up.md", "./build-ticket-conventions.md", "../decisions/0019-archiving-a-task-reuses-cancelled-date-and-media-files-live-in-r2.md", "../decisions/0024-recurring-tasks-run-on-a-schedule.md", "../decisions/0032-v1-and-v2-live-on-their-own-branches.md"]
tags: [artifact]
---

## Question
How does the v2 API move from tasko-cloudflare (Hono, D1, Workers) to
tasko-go, and in what order?

## Short answer
- **The API stays the same; only the server changes.** tasko-go answers
  every route of tasko-cloudflare's `v.2` branch with the same paths,
  status codes and JSON, so tasko-flutter only changes `API_URL`. No route
  is redesigned while porting.
- **Stack (owner, 2026-12-09):** Go with **Fiber v3**, **MySQL 8** (already
  installed on this machine), and it runs **locally** for now. Hosting is
  not decided.
- **Nine API tickets, v2-A26 to A34:** the foundation, the seed, then one
  group of routes per ticket in F-order, each one porting its vitest files
  to Go tests. The last one is the cutover: the app runs against tasko-go
  on the emulator.
- **Then the two uploads tasko-cloudflare never built,** re-filed in
  tasko-go: the profile photo (v2-A10) and image and file proofs (v2-A18),
  kept on disk. Their app halves stay v2-B13 and B24.
- **The work is mostly SQL dialect:** D1 is SQLite. The two traps are
  `||`, which in MySQL means OR and not concatenation, and SQLite's text
  dates, which must leave the API in exactly the same string format.

## Detail

### What moves
tasko-cloudflare `v.2`, about 2,700 lines in `src/`:

| File | Routes |
|---|---|
| `index.ts` | `GET /` (health), `GET /me`, `GET /users`, middleware order |
| `auth.ts` | `/auth/login`, `/auth/logout`, `/me/password`, `PATCH /me`, `requireUser`, `requirePasswordChanged` |
| `tabs.ts` | `/tabs`, `/tabs/:kind/:id/tasks`, `/tabs/:kind/:id/members` |
| `tasks.ts` | tasks, personal tasks, sub-tasks, status, detail, archive, comments, reviews, deadline requests |
| `projects.ts` | create, get, edit, cancel, reopen, clone, members |
| `discussions.ts`, `notifications.ts`, `logs.ts` | Discussion, the bell, the four activity logs (0014, read by no mobile screen per 0034 but still served) |
| `media.ts` | folders, a task's files, signed file links |
| `recurring.ts` (+ `repeat.ts`) | schedules and `runDue`, the cron |
| `activity.ts` | writing the activity log and notifications |

The same branch also holds 11 migrations, `seed/` (seed, cases, calendar,
`variants.json` → `variants.sql`), `scripts/variants-sql.ts` (which also
exports the Flutter fixture), and 42 vitest files.

### How it is built
- **Layout:** `main.go` plus one file per old `src/` file in one
  `package main`, until a file grows past what one reader holds. Plain SQL
  through `database/sql` and `go-sql-driver/mysql`, as the Hono code has
  plain SQL. No ORM.
- **Config from the environment** (or a `.env` file): `DB_HOST`, `DB_PORT`,
  `DB_NAME`, `DB_USER`, `DB_PASSWORD`, `TEST_DB_NAME`, `SERVER_PORT` (9000;
  the app reaches it with `adb reverse tcp:9000 tcp:9000`), `MEDIA_DIR`,
  `MEDIA_URL_KEY`.
- **Schema:** one MySQL baseline migration, the D1 schema as it stands
  after 0011, not the 11 steps replayed. There are no real users, so no
  data moves (the live D1 holds seed data only). It is applied by a small
  runner embedded in the binary that records applied files in a
  `migrations` table.
- **Passwords and tokens stay compatible:** the stored
  `pbkdf2_sha256$iter$salt$hash` format and the SHA-256 token hash are kept
  (`crypto/pbkdf2` is in the standard library), so the seed's hashes and the
  password "password" work unchanged.
- **Media:** files sit in `MEDIA_DIR` on disk instead of R2. Links are
  signed with the same HMAC scheme. So the photo and proof tickets (v2-A10,
  A18, B13, B24) no longer wait on R2 (tasko-cloudflare #87).
  Next, by [0042](../decisions/0042-proofs-and-discussion-files-live-in-google-drive.md),
  proofs and discussion files move to Google Drive and `MEDIA_DIR` becomes
  their cache; see the [Drive files tickets](./v2-drive-files-tickets.md).
- **Uploads** (A10, A18) take the file as the raw request body, not a
  multipart form. The type is read from the bytes, not from `Content-Type`.
- **The cron:** a ticker in the same process runs `runDue` every 15
  minutes. `go run . run-due` runs it once, for tests and demos (it stands
  in for `wrangler dev --test-scheduled`).
- **Errors:** Hono's `HTTPException` answers with the message as plain
  text, and some routes return `{ error }` JSON. Fiber's error handler
  reproduces both shapes exactly.

### SQLite to MySQL: what changes in the SQL
Counted in `src/` and `migrations/`:

| SQLite | MySQL | Where |
|---|---|---|
| `datetime('now')`, `datetime('now','+30 days')` (74) | `UTC_TIMESTAMP()`, `+ INTERVAL 30 DAY` | everywhere |
| `a \|\| b` string concatenation | `CONCAT(a, b)` (in MySQL `\|\|` is OR, which fails silently) | task codes in `tasks.ts`, `projects.ts` |
| `printf('%04d', n)` | `LPAD(n, 4, '0')` | task codes |
| `... RETURNING ...` (13) | `LastInsertId()` then a select, in one transaction | `tasks.ts`, `projects.ts`, `recurring.ts` |
| `db.batch([...])` (23) | one transaction | everywhere |
| `insert or ignore`, `on conflict` | `INSERT IGNORE`, `ON DUPLICATE KEY UPDATE` | reads, members |
| `collate nocase` | the default `utf8mb4_0900_ai_ci` (case-insensitive already) | login, `PATCH /me` |
| `autoincrement`, `glob`, `strftime` | `AUTO_INCREMENT`, `LIKE`/`REGEXP`, `DATE_FORMAT` | migrations, seed |
| text dates (`'2026-12-09 09:00:00'`) | `DATETIME`/`DATE` columns, formatted back to the same string on the way out | every JSON date |

`json_extract` works the same in both.

### How "the same API" is checked
- Each route ticket ports its vitest files to Go tests (`go test`,
  `net/http/httptest` against the Fiber app, a `tasko_test` database that
  is emptied and re-seeded before each test, as `apply-migrations.ts` does
  now). Same cases, same expectations; a case is dropped only with a
  reason in the PR.
- Many tests reach into `env.DB` for setup and checks (38 of 42 files).
  Those become direct SQL on the test database.
- Cutover (A34): the app on the emulator against tasko-go, running the F1
  to F8 demos from their ticket notes.

### Tickets
All in tasko-go. Kinds follow [build ticket conventions](./build-ticket-conventions.md).
IDs carry on from F8.

| ID | What | Needs |
|---|---|---|
| v2-A26-SA | **Foundation.** Fiber v3 app; config from the environment; the MySQL baseline schema and its runner; `GET /`; the error shapes; the test harness (empty, re-seed, a logged-in request helper); a README on running it locally against MySQL | — |
| v2-A27-SA | **Seed in MySQL.** `seed.sql`, `cases.sql`, `calendar.sql` and the variants generator ported (it reads the same `variants.json`, writes MySQL, and still exports the Flutter fixture and the sample media files, now into `MEDIA_DIR`). `seed.test.ts`, `variants.test.ts`, `users-sql.test.ts`, `variants-sql.test.ts`, `cases.test.ts` ported | v2-A26 |
| v2-A28-SA | **Auth and me.** Login, logout, bearer tokens, the forced password change (0037), `/me`, `PATCH /me` (0039: an email change signs out), `/me/password`, `/users`. `auth`, `password`, `profile`, `users` tests | v2-A27 |
| v2-A29-SA | **Tabs and Home (F1).** `/tabs` without cancelled projects, a tab's tasks and members; notifications and their targets; the activity writer and `notify`. `tabs`, `tabs-cancelled`, `empty-home`, `notifications`, `notification-targets`, `activity` tests | v2-A28 |
| v2-A30-SA | **Projects (F3).** Create, get, edit, cancel, reopen, clone with task codes (`CONCAT`, `LPAD`), members, one owner (0023). `projects`, `project-info`, `project-clone-cancel`, `project-variants`, `members` tests | v2-A29 |
| v2-A31-SA | **Tasks and detail (F4, F5).** Create with proof rule and reviewers (0040), edit, status, sub-tasks (0028), detail and its variants, archive, comments, reviews, submissions, deadline requests, read-only. `tasks`, `create-and-review`, `status`, `subtasks`, `detail`, `detail-variants`, `review`, `submissions`, `read-only`, `schema-v2` tests | v2-A30 |
| v2-A32-SA | **Discussion, logs and Media (F6, F7).** Discussion and reads, the four logs, Media folders and files, signed links served from `MEDIA_DIR`. A port only: the uploads tasko-cloudflare never built are A10 and A18 below. `discussions`, `discussion-variants`, `logs`, `media`, `media-variants` tests | v2-A31 |
| v2-A33-SA | **Recurring (F8).** Schedule routes, `runDue` with the UTC+7 date steps, the in-process ticker and `-run-due`. `recurring`, `cron`, `repeat-to-schedules` (as a schema check only), `repeat` tests | v2-A31 |
| v2-A34-SA | **Cutover.** Every ported suite green; the app on the emulator with `API_URL` pointed at tasko-go runs the F1–F8 demos; tasko-flutter's README says to run tasko-go; tasko-cloudflare is frozen (read-only, kept for reference) | v2-A32, v2-A33 |
| v2-A10-SA | **Profile photo** (0039), re-filed from tasko-cloudflare #91. `PUT /me/avatar`: a JPG or PNG up to 5 MB, kept in `MEDIA_DIR`; a new one replaces the old. `avatar` is a signed link, or null, on every user payload: `/me`, login, members, assignees, comment authors, notification actors | v2-A28, v2-A32 |
| v2-A18-SA | **Image and file proofs** (0030), re-filed from tasko-cloudflare #106. `POST /tasks/:id/proof`, the name in `?name=`, up to 10 MB: an Image task takes a JPG or PNG, a File task any type (narrowed to documents by v2-A35), a Link task no upload. An Image or File task now refuses a link (owner, 2026-12-04). The task detail sends an uploaded proof as a signed link | v2-A31, v2-A32 |

No Flutter ticket for the move itself: the app already reads `API_URL`
from `--dart-define`. The app halves of the uploads stay in tasko-flutter:
B13 (Change photo, and the photo on every avatar) needs A10, and B24
(picking a photo or file as a proof) needs A18.

When A34 merges, the v2 app runs against a Go server and a MySQL database
on this machine, with the same behaviour it has against tasko-cloudflare.
With A10, A18, B13 and B24, the photo and file proofs work too, which
tasko-cloudflare never had.

## What would change my mind
- If the ported tests turn up many places where MySQL answers differently
  (ordering of ties, date edges), a black-box check is added: the same
  requests against both servers on the same seed, with the JSON compared.
- If hosting is chosen to be serverless, the in-process cron and the media
  folder are revisited (a scheduler and object storage).

## Open questions
Tracked in [tasko-go #1](https://github.com/arcbyte-lab/tasko-go/issues/1).

1. **Hosting.** Local first (owner, 2026-12-09). Where it runs after that
   decides how the cron and media are hosted.
2. **Branch.** tasko-go has only `master`. Is v2 built on `master`, or on a
   `v.2` branch to match 0032?
3. **tasko-cloudflare after cutover.** Frozen as a reference (this plan's
   default), archived on GitHub, or kept deployed as staging until a host
   is chosen?
4. **Staging.** Today staging is the deployed Worker. Until hosting is
   chosen, is "staging" just the local tasko-go, or is the Worker kept
   running?

---
Part of [Tasko](../README.md)
