---
title: v2 keeps archive, not delete, in task detail; a proof can be an image, a file or a link
idea: tasko
lens: intelligence
kind: decision
status: draft
source: claude-opus-5.5 (claude-code)
evidence: none
created: 2026-12-01
updated: 2026-12-14
inputs: ["./0007-server-rules-settled-in-the-api-review.md", "./0019-archiving-a-task-reuses-cancelled-date-and-media-files-live-in-r2.md", "./0027-v2-is-every-frame-on-frames-v2.md", "../assets/tasko-figcraft.figcraft"]
tags: [artifact, decision]
---

> **Storage replaced** on 2026-12-14 by [0042](./0042-proofs-and-discussion-files-live-in-google-drive.md):
> image and file proofs live in Google Drive, not R2. The rest stands.

## Decision
The owner chose both in chat on 2026-12-01.

**Archive stays.** In Frames v.2, the task detail's "…" menu offered
Delete, with a hard-delete confirm. The owner kept archive as 0019 defines
it (the row stays, `cancelled_date` is set) and had the frame fixed instead.
This is the one case where the frame lost to a decision (an exception to
0027). In FigCraft:
- `more ! menu` now reads Archive.
- `home ! task-detail ! delete-confirm` is renamed to `… ! archive-confirm`
  and reads "Archive “…”? It leaves every list, with its 3 sub-tasks. Its
  proofs and discussion are kept."
- The recurring detail's menu still reads Delete, since 0024 does delete a
  schedule.

**A proof can be an image, a file or a link.** This amends 0007 ("a proof is
a link").
- A task's proof rule is one of None, Image, File or Link ("Proof: Image"
  in the frames).
- Image and file proofs are uploaded to Cloudflare R2, like Media files
  (0019), and served by signed URL.
- Every submission is listed in the submissions sheet, newest first, with
  its review state and the reviewer's decline note.

## Context
Phase 4 of the [v2 build phases](../hacker/v2-frames-build-phases.md) draws
both. The delete frame contradicted 0019. The submissions sheet shows a
.png, a link and a .pdf, which contradicts 0007.

## What each lens said
- **Hound:** not consulted.
- **Hipster:** the frames already draw file proofs. The archive item keeps a
  trash icon for now, because the file has no archive icon.
- **Hacker:** file proofs reuse the R2 upload path from A5. `proofs` needs a
  kind (image, file or link), plus a file key or a URL.
- **Hustler:** not consulted.

## Options rejected
- **Hard delete with cascade:** it can't be undone, and it drops the review
  history.
- **Links only:** the drawn submissions sheet would show fake file rows.

## How we will know we were wrong
- Archived tasks pile up and people ask for a real delete.
- R2 storage for proofs grows faster than for Media.

---
Part of [Tasko](../README.md)
