---
title: Proofs and discussion files live in Google Drive, and a comment can carry files
idea: tasko
lens: intelligence
kind: decision
status: draft
source: claude-opus-5.5 (claude-code)
evidence: none
created: 2026-12-14
updated: 2026-12-14
inputs: ["./0019-archiving-a-task-reuses-cancelled-date-and-media-files-live-in-r2.md", "./0026-tapping-an-image-in-media-opens-an-in-app-viewer.md", "./0030-v2-keeps-archive-and-proofs-can-be-files.md", "./0035-discussion-is-text-only.md", "../hacker/tasko-go-migration-plan.md", "../assets/tasko-figcraft.figcraft"]
tags: [artifact, decision]
---

## Decision
tasko-go handles a task's proofs and a discussion's attachments the way the
web app (tasko-app) does, with Google Drive as the real store. The owner
chose these in chat on 2026-12-14:

1. **Uploaded proofs and discussion files are kept in Google Drive.** This
   replaces Cloudflare R2 in
   [0019](./0019-archiving-a-task-reuses-cancelled-date-and-media-files-live-in-r2.md)
   (item 2) and [0030](./0030-v2-keeps-archive-and-proofs-can-be-files.md),
   and the disk-only storage in the
   [migration plan](../hacker/tasko-go-migration-plan.md).
2. **A comment can carry files**, with or without text. This replaces
   [0035](./0035-discussion-is-text-only.md), and brings back "Discussion
   uses the same viewer" from
   [0026](./0026-tapping-an-image-in-media-opens-an-in-app-viewer.md).
3. **tasko-go connects with a service account** and its credentials file,
   as the owner's practice project GoApi does. GoApi is a reference for the
   connection only.

Claude proposed these differences from tasko-app. The owner saw them in
chat and asked for this note without objecting:

- **Files stay private.** tasko-app shares each file with anyone who has
  the link, for good. tasko-go keeps its signed links, which last an hour,
  and fetches from Drive behind them.
- **Images are stored as JPEG, not WebP.** Go has no WebP encoder in its
  standard library.
- **An image proof can be 10 MB, not 2 MB.** The server shrinks it anyway.

The profile photo (0039) stays on the server's disk.

## Context
The plan to move to tasko-go put files on disk so they need not wait for
R2. tasko-app's code already keeps both kinds of file in Drive: one storage
class, a folder per task, and the Drive ID saved on `proofs` and
`attachments`.

## What each lens said
- **Hound:** not consulted.
- **Hipster:** Frames v.2 already draws a message with images
  (`discussion ! conversation-images`). It draws no document in a message.
- **Hacker:** the server's disk becomes a cache, so a wiped disk loses no
  proof. The cost is a Google dependency: when Drive is down, uploads fail.
- **Hustler:** not consulted.

## Options rejected
- **Disk only:** a wiped disk loses every proof.
- **Cloudflare R2:** never turned on, and tasko-app's files aren't there.
- **tasko-app's login** (one Google user's OAuth token): the owner chose
  the service account.
- **Public Drive links:** whoever gets a link keeps the file. tasko-app's
  own rules list short-lived links as wanted but not built (MEDIA-10).

## How we will know we were wrong
- Uploads fail or feel slow because of Drive's limits or outages.
- People can't read small text in a shrunk screenshot.

## Open questions
Settled by the owner on 2026-12-14:

1. ~~**Proof flow.**~~ In tasko-app, people add, replace or delete up to 10
   proofs, then send the task to review. In tasko-go, uploading a proof
   sends it to review. tasko-go's flow stays, as the v2 screens are built
   around it and 0030 keeps every submission.
2. ~~**Which Shared Drive.**~~ The owner's Shared Drive "Project", ready on
   2026-12-14. Tasko's files go under its `Tasko App` folder.

Tickets: [Drive files](../hacker/v2-drive-files-tickets.md).

---
Part of [Tasko](../README.md)
