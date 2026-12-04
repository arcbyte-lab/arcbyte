---
title: v2 F6 tickets — Discussion, text only, data → logic → presentation
idea: tasko
lens: hacker
kind: spec
status: draft
source: claude-opus-5.5 (claude-code)
evidence: none
created: 2026-12-04
updated: 2026-12-04
inputs: ["./v2-plan-builds-ground-up.md", "./v2-stock-take-reshape-not-rewrite.md", "./v2-f5-task-detail-tickets.md", "../decisions/0029-clone-and-cancel-a-project.md", "../decisions/0034-the-mobile-app-shows-no-activity-log.md", "../decisions/0035-discussion-is-text-only.md", "../assets/tasko-figcraft.figcraft"]
tags: [artifact]
---

## Question
Which tickets build feature **F6, Discussion, text only**, in what order,
on F5?

## Short answer
- Four tickets: two data (discussion variants; a read-only flag for a
  cancelled project's tasks), one logic (Discussion on the fixture), one
  presentation (the list and the conversation against their frames).
- Most of it is built. Tasko-API lists the viewer's threads with unread
  counts and search (`GET /discussions`), marks one read, and takes
  comments. The app has the Discussion tab and the conversation (B32),
  text only since 0035. The stock-take keeps them.
- The gaps: the fixture has no threads (`discussions()` returns none), so
  no variant can be shown or tested; the app can't tell a cancelled
  project's task is read-only, because the server doesn't say (found in
  F5, B23); and the screens haven't been checked against the frames in
  dark and light.
- Settled by the owner on 2026-12-04 (see [Open questions](#open-questions)):
  the conversation shows comments only, no event lines (0034); and the
  nav bar's Discussion icon gets a dot while anything is unread.

## Detail

Frames (FigCraft, Frames v.2):
- `discussion ! default`: the title, search, "1 UNREAD", and one row per
  thread: the last author's avatar, the task's name (bold when unread),
  "Deddi: Mantap" (or "You: …"), the code and how long ago, and a dot
  when unread.
- `discussion ! conversation`: the back pill (DISCUSSION), the task's
  name, code and place; "Start of conversation" with its day; day pills
  between days; each comment's avatar, name ("You"), time and text; the
  composer. Its **event line**, "You assigned Deddi · Nov 5", is not built
  (0034; owner, 2026-12-04).
- `nav-bar`: gains a dot on the Discussion icon while anything is unread
  (owner, 2026-12-04).
- `discussion ! conversation-images`: not built (0035).

Already in F5: a task's own thread inside its detail (`home ! task-detail !
discussion`). F6 is the tab that lists every thread.

Not in F6: images or files in comments (0035); notifications for new
comments.

Demo: as Mira, open Discussion: "2 UNREAD", unread rows on top in bold
with a dot. Search "TECH-00" narrows the list. Open an unread thread: its
days are split by pills, and going back clears its dot. Reply; the row
moves to the top with "You: …". Open the cancelled project's thread: it
reads, with no composer.

### Data

| ID | What | Needs |
|---|---|---|
| v2-A19-DM | **Discussion variants** (rule 9) in `seed/variants.json`, for Mira: threads with unread comments from others; read ones; one whose last comment is hers ("You: …"); a long task name and a long last comment; a thread over several days; a division task's thread; one in the cancelled project (0029: kept in Discussion, read-only); more than one page of search hits. The script writes `discussion_reads` from a new `reads` list. The fixture is exported | v2-A16 |
| v2-A20-SA | **A cancelled project's tasks say they are read-only.** `GET /tasks/:id/detail` and each `GET /discussions` row send `readOnly` (the task's project is cancelled, 0029). Writes are already refused (v2-A14) | v2-A19 |

### Logic

| ID | What | Needs |
|---|---|---|
| v2-B28-HL | **Discussion on the fixture.** The fixture's `discussions()` lists the viewer's threads as the server does: newest last comment first, its author and text, the unread count from the seeded reads, search by name or code, cancelled projects kept and read-only; `markDiscussionRead` clears a thread. The list cubit loads and searches; opening a conversation marks it read and the list shows it on return; sending a comment moves the thread to the top; a read-only thread refuses to send. HTTP reads `readOnly` on the detail and the rows (closing F5's gap). The nav bar's unread state comes from the same count, and updates when a thread is read or the tab reloads | v2-A20, v2-B23 |

### Presentation

| ID | What | Needs |
|---|---|---|
| v2-B29-AS | **The Discussion list and conversation against their frames**, with a widget test per variant in dark and light. The list: "n UNREAD", an unread row (bold, the dot), "You: …", a long name and preview, an empty list, no search hits, loading and error. The nav bar: the dot on the Discussion icon with something unread, none without. The conversation (comments only, no event lines): "Start of conversation" with its day, day pills, "You", a long comment, the composer, read-only (no composer, a note why), and tapping the name opens the task. Restyles only where a variant shows a gap | v2-B28 |

When the last of these merges, every thread the viewer can see is in
Discussion, read and unread, searchable, and answerable where the task is
open, and both screens match Frames v.2.

## What would change my mind
- If people miss replies because nothing tells them (no notification for
  a comment), a `comment_added` notification comes back as its own ticket.
- If the list gets long (it stops at 100 threads), it pages like the
  notifications (v2-B11).

## Open questions
Settled by the owner on 2026-12-04 ("yes to all"):

1. ~~**Event lines in the conversation.**~~ Comments only, as
   [0034](../decisions/0034-the-mobile-app-shows-no-activity-log.md)
   keeps the activity log out of the app; the frame drops the event line.
2. ~~**An unread mark on the nav bar.**~~ A small dot on the Discussion
   icon while any thread has something unread; the nav-bar frame gets it.

---
Part of [Tasko](../README.md)
