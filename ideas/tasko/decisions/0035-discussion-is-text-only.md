---
title: Discussion is text only; comments carry no photos or files
idea: tasko
lens: intelligence
kind: decision
status: superseded
source: claude-opus-5.5 (claude-code)
evidence: none
created: 2026-12-02
updated: 2026-12-14
inputs: ["./0026-tapping-an-image-in-media-opens-an-in-app-viewer.md", "./0027-v2-is-every-frame-on-frames-v2.md", "../hacker/v2-frames-build-phases.md"]
tags: [artifact, decision]
---

> **Superseded** on 2026-12-14 by [0042](./0042-proofs-and-discussion-files-live-in-google-drive.md):
> a comment can carry files again, kept in Google Drive.

## Decision
A Discussion comment is **text only** in v2. There is no attach button in
the composer, and comments carry no photos or files. The frame
`discussion ! conversation-images` and its attach button are not built.

Images still live in Media: a task's attachments and proofs, opened in the
in-app viewer (0026). The viewer is the same one Discussion would have used.

This drops the "Discussion uses the same viewer" part of 0026 and the
Discussion half of B35.

## Context
B35 built the image viewer for Media. Its Discussion half was blocked:
comments carry no attachments, neither in the API (A6) nor in the app.
The owner parked the question until phase 2 was done, then answered in
chat on 2026-12-02: "leave chat text-only". The composer's attach button,
greyed out meanwhile, is removed.

## What each lens said
- **Hound:** no user input.
- **Hipster:** files already have a home (Media, proofs); one place to
  look is simpler than two.
- **Hacker:** no API change; the app drops one button.
- **Hustler:** not consulted.

## Options rejected
- **Comments with photos.** Needs comment attachments in the API, upload,
  and a ticket; the owner chose not to.

## How we will know we were wrong
People paste links to photos in comments, or ask to send a screenshot in a
chat.

---
Part of [Tasko](../README.md)
