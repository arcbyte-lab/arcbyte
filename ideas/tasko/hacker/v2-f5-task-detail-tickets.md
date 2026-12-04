---
title: v2 F5 tickets — Task detail, sub-tasks and proofs, data → logic → presentation
idea: tasko
lens: hacker
kind: spec
status: draft
source: claude-opus-5.5 (claude-code)
evidence: none
created: 2026-12-04
updated: 2026-12-04
inputs: ["./v2-plan-builds-ground-up.md", "./v2-stock-take-reshape-not-rewrite.md", "../decisions/0004-checkbox-goes-to-review-only-when-needed.md", "../decisions/0018-detail-edit-saves-explicitly-and-the-strip-counts-all-my-tasks.md", "../decisions/0019-archiving-a-task-reuses-cancelled-date-and-media-files-live-in-r2.md", "../decisions/0022-a-task-is-moved-on-in-task-detail-not-by-a-list-checkbox.md", "../decisions/0028-sub-tasks-follow-the-full-task-flow.md", "../decisions/0029-clone-and-cancel-a-project.md", "../decisions/0030-v2-keeps-archive-and-proofs-can-be-files.md", "../decisions/0040-a-task-is-reviewed-by-its-creator-or-the-managers-of-its-place.md", "../assets/tasko-figcraft.figcraft"]
tags: [artifact]
---

## Question
Which tickets build feature **F5, Task detail, sub-tasks and proofs**, in
what order, on F4?

## Short answer
- Eight tickets: three data (detail variants; submissions with their kind
  and review result, and the proof rule in edit; image and file proofs in
  R2), two logic (the detail's flow; image and file proofs), three
  presentation (the detail and its sub-tasks; edit mode and its sheets;
  the more menu, archive, extension and submissions sheets).
- Much is built. Tasko-API moves a task through its statuses with a link
  proof, reviews it (0040), runs sub-tasks and their parent gate (0028,
  A19), comments, extension requests and archive (0030). The app's task
  detail (B44) draws the page; the stock-take keeps it but notes its sheets
  and more menu are still v1.
- The gaps: the SUBMISSIONS sheet needs each proof's kind and its review
  (Under Review, Declined with the reviewer's note); edit can't change the
  proof rule; and image and file proofs need R2 (Tasko-API #87), so they
  get their own tickets, as F2's photo did.
- Settled by the owner on 2026-12-04 (see [Open questions](#open-questions)):
  the detail lists who reviews and the REVIEWER sheet goes; the task's own
  comments are built here, the Discussion tab in F6; and until R2 is on, an
  Image or File task takes a link as its proof.

## Detail

Frames (FigCraft, Frames v.2, `home ! task-detail ! *`):
- `home ! task-detail`: the back pill, title, code and project, priority,
  "Due Oct 3, 17:00 · 4d late", the assignee, "Reviews: Ana", "Proof:
  Image", the description, SUB TASKS "1 of 3" with rows and "+ Add
  sub-task", and the status card (Waiting → In Progress → Review → Done)
  with its button ("Start Working", "Submit proof").
- `… ! sub-task ! add` and its assignee sheet; `… ! sub-task ! actions`
  (swipe left: edit and delete).
- `… ! edit` (Cancel, Save changes, 0018) and its assignee, priority,
  proof and **reviewer** sheets.
- `… ! more-menu` (Archive) and `… ! archive-confirm` ("It leaves every
  list, with its 3 sub-tasks. Its proofs and discussion are kept.").
- `… ! extension-sheet`: current due, new due, a required reason, Send
  request.
- `… ! submission-history-sheet`: SUBMISSIONS · 3, each with its file or
  link, who and when, and Under Review or Declined with the note.
- `… ! discussion`: the task's comments inside the detail, built here;
  the Discussion tab that lists every thread is F6.

Not in F5: the Discussion tab (F6), Media (F7), and a recurring
occurrence's detail (`recurring ! occurrence ! task-detail`, F8).

Demo: as Budi in tasko-web, open his task with a Link proof, start it,
add a sub-task, tick it, and submit a link. As Ana (PIC), decline it with
a note; Budi sees it in the submissions, sends a new link, and Mira (the
owner) approves it. As Mira, edit another task's due date and proof rule;
as Budi, its assignee, ask for an extension instead (0018). Archive a task
as its creator.

### Data

| ID | What | Needs |
|---|---|---|
| v2-A16-DM | **Detail variants** (rule 9) in `seed/variants.json`: a task with several submissions (declined with a note, then under review); a task with a pending extension request; a parent with sub-tasks in every state, some needing proof; a task with comments. The fixture is exported | v2-A15 |
| v2-A17-SA | **Submissions and the proof rule in edit.** The detail's `proofs` carry each submission's kind (link, image, file), its name and size for a file, who sent it and when, and its review: pending, approved or declined with the reviewer's note. `PATCH /tasks/:id` takes `proofRule` from a reviewer (0040), not while the task is in review. The detail sends who reviews (0040): the members who may decide it, for the reviewer chip | v2-A16 |
| v2-A18-SA | **Image and file proofs** (0030, 0019). Submitting a proof takes an image or file upload into R2, as Media does, up to the size Media allows; the submission keeps its R2 key and is served by a signed link | v2-A17, Tasko-API #87 (R2) |

### Logic

| ID | What | Needs |
|---|---|---|
| v2-B23-HL | **The detail's flow, on the fixture.** One cubit drives: the status button for the viewer (start; submit a link proof; approve or decline with a note, by a reviewer per 0040; mark done when no proof is needed); the parent gate (0028: no review or done while a sub-task is open); sub-tasks (add with an assignee, rename, delete, tick when it needs no proof); edit mode with one explicit save (0018; the assignee can't change the due date, only ask for more time); the task's own comments (read and post); the extension request; archive by the creator (0030); and read-only in a cancelled project (0029). Until B24 lands, an Image or File task takes a link as its proof, with a hint to share a link to the file (the server already accepts one). The submissions list reads A17's shape | v2-A17, v2-B21 |
| v2-B24-HL | **Image and file proofs.** For a task whose rule is Image or File, Submit proof stops taking a link and picks from the phone (a photo for Image, any file for File), refuses one over the limit before sending, uploads it, and shows it in the submissions; an image opens in the viewer (0026) | v2-A18, v2-B23 |

### Presentation

| ID | What | Needs |
|---|---|---|
| v2-B25-AS | **The detail and its sub-tasks against their frames**, with a widget test per variant in dark and light: each status and the button each viewer sees; overdue ("4d late"); a long title and description; the parent gate with "1 of 3"; add sub-task with its assignee; swipe actions; a sub-task's own detail; the reviewer chip ("Reviews: Ana, Mira", "Ana +2", tap for the list); the task's comments and composer; read-only; loading and error. Restyles only where a variant shows a gap; the old v1 sheets it still opens are replaced | v2-B23 |
| v2-B26-AS | **Edit mode and its sheets**: Cancel and Save changes; the assignee, priority and proof sheets (the ones F4 restyled); the due date for a reviewer but not the assignee (0018). No REVIEWER sheet (0040); the frames drop it too. Dark and light | v2-B23 |
| v2-B27-NS | **The more menu, archive, extension and submissions sheets**, drawn and built: Archive and its confirm (with the sub-task count), REQUEST EXTENSION (current and new due, a required reason), SUBMISSIONS (each kind, its state and the decline note). Dark and light, with a long reason and an empty history | v2-B23 |

When the last of these merges, a task can be followed through from start to
done in the app, with its sub-tasks, edits, extensions and proofs, and the
detail matches Frames v.2.

## What would change my mind
- If R2 stays off for long (Tasko-API #87), A18 and B24 move after F6, and
  F5 ships with a link standing in for every proof (open question 3).
- If the detail's v1 sheets turn out to be more than restyling, B25 splits
  into the page and the sub-tasks.

## Open questions
Settled by the owner on 2026-12-04:

1. ~~**Who reviews, on the detail.**~~ The chip lists who can review
   ("Reviews: Ana, Mira", or "Reviews: Ana +2" when long), tapping it shows
   the full list, and the REVIEWER sheet goes (0040); the frames get the
   same change.
2. ~~**The task's discussion inside the detail.**~~ F5 builds the detail's
   own thread (B23, B25); F6 builds the Discussion tab that lists every
   thread.
3. ~~**Image and file proofs before R2.**~~ Until A18 and B24 land, an Image
   or File task takes a link as its proof (for example a shared-drive link),
   so nobody is stuck. Once they land, such a task asks for an upload.

---
Part of [Tasko](../README.md)
