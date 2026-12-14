---
title: v2 Drive files tickets — proofs and discussion attachments in Google Drive
idea: tasko
lens: hacker
kind: spec
status: draft
source: claude-opus-5.5 (claude-code)
evidence: none
created: 2026-12-14
updated: 2026-12-14
inputs: ["../decisions/0042-proofs-and-discussion-files-live-in-google-drive.md", "../decisions/0026-tapping-an-image-in-media-opens-an-in-app-viewer.md", "../decisions/0030-v2-keeps-archive-and-proofs-can-be-files.md", "./tasko-go-migration-plan.md", "./v2-f5-task-detail-tickets.md", "./v2-f6-discussion-tickets.md", "./build-ticket-conventions.md", "../assets/tasko-figcraft.figcraft"]
tags: [artifact]
---

## Question
Which tickets make tasko-go keep proofs and discussion attachments in
Google Drive ([0042](../decisions/0042-proofs-and-discussion-files-live-in-google-drive.md)),
and in what order?

## Short answer
- Seven tickets: five in tasko-go (file rules, the Drive store, proofs,
  comments with files, variants), then two in tasko-flutter (logic, screens).
- Both kinds of file share **one path**: check, shrink the image, write to
  `MEDIA_DIR`, upload to Drive, save the row. `MEDIA_DIR` becomes a cache.
- Proof routes and JSON stay the same. Comments gain `files`.

## Detail

### Order

| Step | ID | Repo | Needs |
|---|---|---|---|
| 1 | v2-A35-SA File rules | tasko-go | v2-A18 (done) |
| 2 | v2-A36-SA The Drive store | tasko-go | v2-A35 |
| 3 | v2-A37-SA Proofs in Drive | tasko-go | v2-A36 |
| 4 | v2-A38-SA Comments with files | tasko-go | v2-A36 |
| 5 | v2-A39-DM Variants | tasko-go | v2-A38 |
| 6 | v2-B35-HL Files in the app | tasko-flutter | v2-A37, v2-A39 |
| 7 | v2-B36-AS The conversation with files | tasko-flutter | v2-B35 |

**Shared Drive: ready** (owner, 2026-12-14). It is named "Project". A
read-only check that day showed the service account can add, trash and
delete files in it. It must be a Shared Drive: a service account has no
storage of its own. Its ID goes in `.env`, not in this note.

### Data

**v2-A35-SA File rules**
- **Why:** tasko-go stores what it receives: any file type, full-size
  photos, and the GPS position inside them.
- **Images:** JPG, PNG, WebP or GIF, read from the bytes. Each is turned
  upright, drawn again as a JPEG and brought under 200 KB (tasko-app's
  limit) by lowering quality, then size. This drops the GPS data. A GIF
  keeps its first frame; transparency becomes white. An image with too many
  pixels is refused before it is decoded.
- **File proofs:** pdf, doc, docx, xls, xlsx, ppt, pptx, txt, csv. This
  replaces "a File task any type" in v2-A18.
- **Discussion files:** any type except tasko-app's blocked ones (php,
  phtml, exe, sh, bat, cmd, com, js, jar, msi, dll, bin) and other image
  formats (SVG, HEIC).
- **Size:** 10 MB per file, before shrinking.
- **Serving:** only images and PDFs open inline; the rest download, with
  `nosniff`, so an uploaded HTML page can't run on the API's address.
- **Adds:** `golang.org/x/image`, to read WebP and resize.
- **Done when:** tests cover a sideways photo, GPS removed, a transparent
  PNG, a huge image, and each refused type.

**v2-A36-SA The Drive store**
- **Connection:** one `drive.Service`, made at startup with
  `option.WithAuthCredentialsFile(option.ServiceAccount, …)`.
- **Settings:** `GOOGLE_DRIVE_CREDENTIALS` (path to the JSON file) and
  `GOOGLE_DRIVE_FOLDER_ID` (the Shared Drive, or a folder in it). Both
  empty: disk only, as today. One empty, or a bad file: the server stops at
  startup. `credentials.json` goes in `.gitignore`.
- **Save:** write to `MEDIA_DIR`, upload, return the path and Drive ID. If
  the upload fails, remove the local file and answer 503.
- **Path**, as in tasko-app: `Tasko App/projects/{project}/tasks/{code}/`
  or `Tasko App/divisions/{division}/tasks/{code}/`, then `proofs` or
  `discussion`, then a random name. It must fit `file`'s 255 characters.
- **Folders:** found or created, one at a time, so two uploads don't make
  the same folder twice.
- **Open:** from `MEDIA_DIR`; if missing and the row has a Drive ID, fetch
  it, keep it there and serve it. Old and seeded files have no ID and still
  open from disk.
- **Remove:** to Drive's trash. Permanent delete needs the Manager role.
- **Rules:** no file is ever shared publicly. Every call has a time limit
  and `SupportsAllDrives(true)`.
- **Schema:** `attachments.drive_file_id`. `proofs` has the column already.
- **Done when:** tests pass against a fake Drive server, with no Google
  account; a live check uploads, opens and trashes one file.

**v2-A37-SA Proofs in Drive**
- **Changes:** `POST /tasks/:id/proof` uses A35 and A36, and saves
  `drive_file_id`. Route, JSON and flow stay: an upload sends the task to
  review.
- **Rules:** the upload finishes before the database transaction starts. If
  the task can't move, the file is removed. If Drive fails, the task doesn't
  move and no proof is saved.
- **Names:** an image's shown name loses its extension, as in tasko-app,
  since the stored file is now a JPEG.
- **Done when:** A18's tests pass with the new rules; a live proof is in
  its Drive folder and opens again after `MEDIA_DIR` is cleared.

**v2-A38-SA Comments with files**
- **Changes:** `POST /tasks/:id/comments` still takes JSON, and also a
  multipart form: `body` and up to 10 `files`. It needs text, files or both.
- **Sends:** each comment has `files`: id, name, type, size, mime, width,
  height and a signed `url`, in the task detail and in the answer. A
  `GET /discussions` row says how many files its last comment has.
- **Saves:** one `attachments` row per file, with its `comment_id`. Media
  lists them with no change.
- **Rules:** all or nothing: if one file fails, no comment is saved and the
  files already uploaded are removed. A cancelled project's task still
  refuses (0029).
- **Body limit:** 32 MB today, and it must fit 10 files of 10 MB. Fiber
  applies it to every route, login too, so the ticket checks what that costs
  in memory and keeps the other routes' limits.
- **Done when:** tests cover text only, files only, both, 11 files, one bad
  file among good ones, and a Drive failure halfway.

**v2-A39-DM Variants**
- **Adds** to `seed/variants.json`: a comment with five images and text; one
  with a single image and no text; one with a PDF and a long file name; one
  with an image and a document; a thread whose last comment is files only.
- **Done when:** `seed variants` puts the sample files in `MEDIA_DIR`, and
  the fixture is exported to tasko-flutter.

### Logic

**v2-B35-HL Files in the app**
- **Comments:** the model, HTTP client and fixture carry `files`. Picking
  adds up to 10; each can be removed before sending. Send works with text,
  files or both. While sending, Send is off. A failure keeps the text and
  the files, so a retry doesn't pick them again.
- **Checks before sending:** type and size, with a message naming the file.
- **Proofs:** the File picker offers only A35's document types; today it
  offers any. A 503 says the file could not be saved, and the task stays.
- **Discussion list:** a last comment with files only reads "sent an
  attachment", after "You:" or the author's name.

### Presentation

**v2-B36-AS The conversation with files**
- **Frame:** `discussion ! conversation-images` (Frames v.2): images under
  the text, three across, and the attach icon in the composer. The same in
  the detail's thread (`home ! task-detail ! discussion`).
- **Tap:** an image opens the viewer from 0026 and swiping stays within that
  message; a document opens on the phone.
- **Not drawn** (see Open questions): a document in a message, and the
  picked files before sending.
- **Done when:** a widget test per variant passes in dark and light, and the
  demo below runs on the emulator.

### Demo
On the local API with Drive on. As Budi, submit a photo as an Image proof:
the task goes to review and the photo is in its `proofs` folder. In the same
task's discussion, send two photos and a PDF. As Ana, open the thread, swipe
the photos and open the PDF; Media lists them all. Stop the server, empty
`MEDIA_DIR` and start it: every uploaded file still opens. Seeded files
don't, as they were never in Drive.

### Not in these tickets
- Replacing or deleting a proof, and a limit of 10 proofs (0042). With no
  delete, that limit would block a task declined ten times.
- Editing or deleting a comment: tasko-go has no route for either.
- Profile photos in Drive.
- Opening tasko-app's files, or moving any data from it.
- Cleaning the cache. `MEDIA_DIR` only grows; add it if the disk fills.

## What would change my mind
- If text in a 200 KB JPEG screenshot is hard to read, raise the limit.
- If uploads feel slow, send to Drive in the background. Then a proof can
  be in review before it is safe in Drive.
- If tasko-go gets more than one server, the folder rule in A36 needs a
  lock they share.

## Open questions
Settled by the owner on 2026-12-14:

1. ~~**Proof flow.**~~ Uploading a proof still sends the task to review
   (0042).
2. ~~**A document in a message, and the picked files above the composer.**~~
   No frame drew them, so B36 followed Media's file tile. The frames now
   match the build: `discussion ! conversation-files` and
   `discussion ! conversation ! files-picked` (2026-12-14).

---
Part of [Tasko](../README.md)
