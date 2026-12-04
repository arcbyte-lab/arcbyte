---
title: v2 F7 tickets — Media and the image viewer, data → logic → presentation
idea: tasko
lens: hacker
kind: spec
status: draft
source: claude-opus-5.5 (claude-code)
evidence: none
created: 2026-12-04
updated: 2026-12-04
inputs: ["./v2-plan-builds-ground-up.md", "./v2-stock-take-reshape-not-rewrite.md", "./v2-f5-task-detail-tickets.md", "../decisions/0019-archiving-a-task-reuses-cancelled-date-and-media-files-live-in-r2.md", "../decisions/0026-tapping-an-image-in-media-opens-an-in-app-viewer.md", "../decisions/0029-clone-and-cancel-a-project.md", "../decisions/0030-v2-keeps-archive-and-proofs-can-be-files.md", "../decisions/0035-discussion-is-text-only.md", "../assets/tasko-figcraft.figcraft"]
tags: [artifact]
---

## Question
Which tickets build feature **F7, Media and the image viewer**, in what
order, on F5?

## Short answer
- Three tickets: one data (Media variants, with sample files in the local
  R2), one logic (Media on the fixture), one presentation (the folders,
  files and viewer against their frames).
- Most of it is built. Tasko-API lists the viewer's folders (projects, and
  each division's tasks outside a project), a folder's task folders, and a
  task's files (attachments and proofs) with a link signed for an hour; it
  serves the bytes from R2 (0019). The app has the Media tab, the Projects
  and Divisions tabs, All, Images and Documents, the image viewer with its
  info sheet and download (0026). The stock-take keeps them.
- The gaps: the seed has no attachments and no bytes, and the fixture's
  media calls return nothing, so no variant can be shown or tested; and
  the screens haven't been checked against the frames in dark and light.
- **Staging needs R2** (Tasko-API #87, the owner's step): until it is on,
  Media works against the local API only, where `wrangler dev` keeps R2 on
  disk. F7 is built and demoed locally, as F1–F6 were (owner, "keep it
  locally").
- Settled by the owner on 2026-12-04 (see [Open questions](#open-questions)):
  Media stays read-only in the app for v2; no upload.

## Detail

Frames (FigCraft, Frames v.2):
- `media ! default`: Media, the Projects and Divisions tabs, "3 PROJECT
  FOLDERS", and one row per folder: its name, "HO:IT · 9 files", the last
  change.
- `media ! project`: the back pill (MEDIA), the folder's name and place,
  "9 TASK FOLDERS", one row per task: its name, "HOIT-000551 · 1 image",
  the date.
- `media ! files`: the task's place and name, All, Images and Documents,
  "4 FILES", the grid: each file's name, size and date.
- `media ! files ! image-viewer`: "1 / 2", the image, its name, size, date
  and uploader; swipe between images.
- `… ! info-sheet`: the name, size and type; TASK with Open task; DETAILS:
  uploaded by, when, dimensions.

Not in F7: uploading from the app (read-only in v2; owner, 2026-12-04); images in comments
(0035); image and file proofs (F5's A18 and B24, which add files that
Media then lists).

Demo, on the local API: as Mira, open Media: the project folders, then
Divisions. Open tasko-web, then a task with two images and a document.
Images narrows the grid. Tap an image: "1 / 2", swipe to the next, swipe
up for the info sheet, Open task goes to its detail. A document opens on
the phone; a link proof opens in the browser. The cancelled project's
folder is still there (0029).

### Data

| ID | What | Needs |
|---|---|---|
| v2-A21-DM | **Media variants** (rule 9) in `seed/variants.json`: `attachments` on Mira's tasks: images with their size, type and dimensions, a PDF and a spreadsheet, a long file name; a task with two images and a document (paging in the viewer, each chip); files in more than one project, in a division's own tasks, and in the cancelled project (0029: kept in Media); a link proof (shows under All only). The script writes `attachments`, and `seed:variants` puts small sample files for them into the local R2, so images load in a local demo. The fixture is exported | v2-A19 |

### Logic

| ID | What | Needs |
|---|---|---|
| v2-B30-HL | **Media on the fixture.** The fixture's `mediaFolders`, `taskFolders` and `mediaFiles` answer as the server does: folders by place with their file count and last change, newest first; task folders with "1 image" or "3 files"; a task's files newest first, each with its type (image, document or link), size, dimensions and uploader; archived tasks left out; cancelled projects kept. The Media cubits load each level, filter by All, Images and Documents, and page the viewer through a task's images only; Open task leads to the task's detail; a failed load can be retried | v2-A21 |

### Presentation

| ID | What | Needs |
|---|---|---|
| v2-B31-AS | **Media and the viewer against their frames**, with a widget test per variant in dark and light: the folder lists (Projects, Divisions, "n PROJECT FOLDERS", an empty tab), a folder's tasks, the file grid (each chip, a long name, a link, an empty chip), the viewer ("1 / 2", swiping, the caption), the info sheet (Open task, dimensions, a file with none), download's done and failed toasts, loading and error. Restyles only where a variant shows a gap | v2-B30 |

When the last of these merges, every file on the viewer's tasks can be
found by place and task, an image opens in the viewer and leads back to
its task, and Media matches Frames v.2. On staging, once R2 is on.

## What would change my mind
- If people need to add files from the phone, an upload ticket per open
  question 1, and A18's upload route is reused for attachments.
- If folders grow past a screen, they page like the notifications
  (v2-B11).

## Open questions
Settled by the owner on 2026-12-04 ("yes to all"):

1. ~~**Uploading from Media.**~~ Media stays read-only in the app for v2,
   as the frames draw it. Files arrive as proofs (links now; images and
   files once A18 and B24 land) or from the web app. Uploading attachments
   is a later feature if people ask for it.

---
Part of [Tasko](../README.md)
