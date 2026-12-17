---
title: End-to-end run, tasko-flutter on tasko-go
idea: tasko
lens: hacker
kind: spike
status: draft
source: claude-opus-5.5 (claude-code)
evidence: strong
created: 2026-12-17
updated: 2026-12-17
inputs: ["./tasko-go-migration-plan.md", "./v2-drive-files-tickets.md", "./tasko-app-api-v2-plan.md", "../decisions/0041-pause-and-start-a-recurring-task-from-its-menu.md", "../decisions/0042-proofs-and-discussion-files-live-in-google-drive.md"]
tags: [artifact]
---

## Question
Does the v2 app work end to end on tasko-go, with files in real Google
Drive, on an Android emulator?

## Short answer
- **Yes.** Every flow in scope passed, with no tasko-go bug found.
- The three gaps the same run found on tasko-app's `/api/v2` don't happen on
  tasko-go: comments with several files, a recurring task's first task at
  create, and its next-run time.
- Three gaps are left, all in tasko-flutter: proof file names, photos on
  person chips, and where Pause sits (0041).

## Detail

**Setup (2026-12-17).** tasko-flutter `v.2` 237d73c (debug APK,
`API_URL=http://localhost:9100`) on the `Pixel_3a_API_35` emulator, with
`adb reverse tcp:9100`. tasko-go `master` 60818c6 on `tasko_db_test` with a
fresh `go run . seed`. Google Drive used tasko-go's service account, with
`GOOGLE_DRIVE_FOLDER_ID` set to a temporary folder in the shared drive that
was moved to the trash afterwards. `MEDIA_DIR` was a scratch folder. The
users were the seed's Ana (admin @tech) and Mira (member @tech).

**Results.**

| Flow | Result |
|---|---|
| Login, Home, search | pass |
| Create a division task (assignee Mira, Image proof) | pass |
| Create a project | pass: the new tab is selected |
| Create a recurring task (weekly Thu 09:00) | pass: first task made at create; `nextRunAt` = that task's due date, as `recurring.go` defines it |
| Pause, Start, Stop recurring | pass |
| Profile: name, photo, password | pass: old password refused, new one works, the app stays logged in |
| Mira: start, add and tick a sub-task, image proof | pass: Submit waits for the sub-tasks; file in Drive under `Tasko App/divisions/tech/tasks/tech-0181/proofs/` (first upload ~20 s, while the folders are made) |
| Comment with two images | pass: both in Drive under `…/discussion/` (on tasko-app this lost every file) |
| Notifications: assigned and sent for review, opening the task from one | pass |
| Ana: view the proof, Approve, Done | pass: the proof opens at once, from tasko-go's disk copy |
| Discussion: unread dot, reply, marked read | pass |
| Media, with `MEDIA_DIR`'s task files deleted first | pass: 3 files fetched back from Drive in under 5 s |

Profile photos stay on tasko-go's disk, not in Drive. That follows 0042,
which puts only proofs and discussion files in Drive, so it isn't a gap.

**Gaps left (tasko-flutter).**
1. A proof picked from the photo picker is sent with the Android media
   number as its name (`1000000035`). Comment files keep their real names.
2. The "Me" and "Reviews: …" chips on task detail, and the assignee picker,
   draw initials even when the person has a photo. The nav bar,
   notifications and Discussion do draw photos.
3. The recurring detail still has Pause and Start in its toolbar, not in
   the "…" menu that 0041 settles. This was already known.

**Smaller observations, not gaps.** Opening the notifications sheet doesn't
mark the items read; "Mark all read" does. Stop recurring asks for no
confirmation.

## What would change my mind
- A run on a real phone, or against a tasko-go deployed elsewhere, that fails
  where the emulator and local server passed.
- Drive acting differently on a busier shared drive. This run used one
  empty temporary folder.

## Open questions
- Should gaps 1 and 2 become tasko-flutter tickets, and should gap 3 get one
  if it has none?

---
Part of [Tasko](../README.md). Same run against tasko-app:
[tasko-app serves tasko-go's API at /api/v2](./tasko-app-api-v2-plan.md).
