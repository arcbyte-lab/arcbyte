---
title: Tapping an image in Media or Discussion opens an in-app viewer with a swipe-up info sheet; documents still open outside
idea: tasko
lens: intelligence
kind: decision
status: draft
source: claude-opus-5.5 (claude-code)
evidence: none
created: 2026-11-30
updated: 2026-11-30
inputs: ["../hipster/hifi-mockup-tickets-for-pen-dev.md", "../hacker/rails-edit-mode-media-and-discussion-build-tickets.md", "../assets/tasko-figcraft.figcraft"]
tags: [artifact, decision]
---

## Decision
In `media ! files`, tapping an **image** opens a full-screen viewer inside
the app. Tapping a **document** still hands it to the phone with
`url_launcher`, as before.

The viewer (`media ! files ! image-viewer` in `tasko-figcraft.figcraft`):

- Black, full screen, no nav bar.
- Top row: back button, an "n / m" counter, download button.
- The image fits the width and is centred. Pinch zooms.
- Below: file name, then size · date · uploader, then page dots.
- Swiping left or right moves between the **images** of the current chip
  (All or Images). Documents are skipped, so the counter counts images only.
- Download saves the image to the phone.
- A grabber sits on the caption. **Swiping up pulls the caption into an
  info sheet** (`media ! files ! image-viewer ! info-sheet`): file name,
  size and type; a **Task** row with the task name, code and project and an
  "Open task" link; and **Details** (uploaded by, upload time,
  dimensions). The image moves up to stay visible above the sheet.
- Swipe up opens the sheet only when the image is not zoomed; zoomed,
  swiping pans the image. Swipe down closes the sheet; with no sheet open,
  swipe down closes the viewer.
- **Open task** opens the task detail. Back from it returns to the viewer
  on the same image, not to Media or Discussion.
- **Discussion uses the same viewer.** Tapping an image in a message opens
  it; swiping moves through that message's images. The info sheet is how
  you get from an image to its task.

This replaces "Tapping an image opens the phone's browser, as the web
does. No viewer is drawn." in H13.

## Context
On 2026-11-30 the owner asked what happens when a user taps a file, was
offered the browser hand-off (the H13 rule) or an in-app viewer, and chose
the viewer: "draw the image viewer".

The same day the owner asked whether Discussion images should lead to the
task detail, and proposed the swipe-up sheet: "open the viewer. if want to
see the detail, scroll up and the sheet about the file and the option to
open task detail shown on it."

## What each lens said
- **Hound:** no user input. Whether people mind leaving the app is a guess.
- **Hipster:** going out to the browser for every image breaks the flow,
  and swiping through a task's images needs a viewer anyway.
- **Hacker:** B25 gets a viewer screen. A page view with a zoomable
  image is plain Flutter. Download needs a save-to-gallery step and its
  permission. Image URLs come from A5 as before.
- **Hustler:** not consulted.

## Options rejected
- **Browser for everything** (the H13 rule). Least code, but every image
  leaves the app.
- **In-app viewer for documents too.** PDF and spreadsheet viewers are
  far more work. The phone's own apps do it better.
- **Tapping a Discussion image opens the task detail.** You would land on
  a screen of fields without seeing the image.
- **A task link in the caption only.** Works, but leaves no room for the
  file's details. The sheet holds both.

## How we will know we were wrong
- People mostly need images on a desktop, and the viewer goes unused.
- The download permission flow costs more than the viewer is worth.
- People never find the swipe-up sheet and ask how to reach the task.

## Open questions
- Share as well as download?
- In Discussion, should the sheet also say which message the image came
  from (sender and time), or link back to it?
- Does A5 return the uploader and dimensions? If not, the Details rows
  shrink to what it does return.

---
Part of [Tasko](../README.md)
