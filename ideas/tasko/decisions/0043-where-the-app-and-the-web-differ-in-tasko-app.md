---
title: Where the app and the web behave differently in tasko-app, and which side wins
idea: tasko
lens: intelligence
kind: decision
status: draft
source: claude-opus-5.5 (claude-code)
evidence: none
created: 2026-12-16
updated: 2026-12-16
inputs: ["../hacker/tasko-app-api-v2-plan.md", "./0024-recurring-tasks-run-on-a-schedule.md", "./0010-adding-a-project-member-needs-no-invitation.md", "./0040-a-task-is-reviewed-by-its-creator-or-the-managers-of-its-place.md", "./0042-proofs-and-discussion-files-live-in-google-drive.md"]
tags: [artifact, decision]
---

## Decision
tasko-app's `/api/v2` follows tasko-go's rules ([plan](../hacker/tasko-app-api-v2-plan.md)),
with the exceptions below, where the web's way wins. Where tasko-go wins,
the app and the web now behave differently on the same data. The owner
settled each point in chat on 2026-12-16.

**The web's way wins in `/api/v2`:**

1. **App uploads are shared like the web's.** Proofs and comment files
   uploaded from the app go to Google Drive with the same "anyone with the
   link" sharing the web uses, so the web can show them. The app itself
   still only gets signed links that last an hour. This overrides "files
   stay private" in [0042](./0042-proofs-and-discussion-files-live-in-google-drive.md)
   for tasko-app only. tasko-go keeps its files private.
2. **Personal tasks keep the web's rules.** tasko-app's `PersonalTask`
   model checks its own status moves (PTASK-05..10). For example, starting
   one needs a deadline, and a sub-task can't start before its parent. The
   app gets a `422` with the web's message where tasko-go would allow the
   move. Getting around the model would mean skipping its checks, and the
   web reads the same rows.
3. **No "approved" notification.** Notifications go through the web's
   `TaskNotifier`, which has no approval notice, so an assignee hears about
   a rejection only. tasko-go tells them both ways.
4. **Recurring schedules run on the web's scheduler** (owner, 2026-12-16,
   building v2-A50). A schedule made in the app is saved as an ordinary web
   template: every day as Daily, weekly on several days as Daily on those
   days, weekly on one day as Weekly, every 2 weeks on one day as Bi-weekly,
   monthly as Monthly (days 1 to 28). Rules the web scheduler can't keep
   (other "every N", yearly, the 29th to 31st, every 2 weeks on several
   days, a start on a later day) are refused with a `422`. The web
   scheduler gained the end conditions of [0024](./0024-recurring-tasks-run-on-a-schedule.md)
   (an end date, or after N tasks). Deleting a schedule archives its tasks
   not started yet instead of deleting them, so their codes are never
   reused.

**tasko-go's way wins, so the app and the web differ:**

5. **Removing a project member unassigns their open tasks.** The web
   refuses to remove someone who still has open tasks in the project. The
   app removes them and unassigns their waiting, on-hold and in-progress
   tasks there ([0010](./0010-adding-a-project-member-needs-no-invitation.md));
   tasks in review keep them. The unassignment is logged like the web's.
6. **One assignee in the app, several on the web.** The app shows a task's
   first assignee, and setting one replaces them all. Any of a task's
   assignees may act as "the assignee" through the app.
7. **Reviewers are [0040](./0040-a-task-is-reviewed-by-its-creator-or-the-managers-of-its-place.md)'s:**
   for a project task, its creator, the project's person-in-charge or
   owner; for a division task, its creator or the division's admins and
   supervisors. The web's own review policy may differ.

## Context
The plan makes tasko-app serve tasko-go's API so the app can switch
backends, with tasko-go's rules winning ("tasko-go rules win", owner,
2026-12-16). Building v2-A47 and A48 showed places where that collides
with what the web already does on the same database. Points 1 to 3 are
where following tasko-go would hide data from the web or weaken its
checks; point 4 keeps one scheduler instead of two.

## What each lens said
- **Hound:** no user evidence. The web team and its users don't know yet
  that the app behaves differently in points 5 to 7.
- **Hipster:** nothing changes in the app's screens; a `422` in point 2 shows
  as the web's message in a toast.
- **Hacker:** points 1 to 4 keep the web's data consistent; points 5 to 7 are
  where the app's code is tasko-go's and the web's is its own.
- **Hustler:** not weighed.

## Options rejected
- **tasko-go wins everywhere.** App files would be private (the web may
  not show them), and personal-task checks would be skipped.
- **A second schedule engine for app-made schedules** (point 4). Every app
  rule would work, but two engines would run side by side and the web
  couldn't edit app-made rules in its form.
- **The web wins everywhere.** Then the app would behave differently
  depending on which backend it talks to, which defeats the switch.

## How we will know we were wrong
- Web users are surprised that a removed member's tasks lost their
  assignee, or that someone acted on a task through the app in a way the
  web would refuse.
- A file uploaded from the app shows up somewhere it shouldn't through its
  shared Drive link.
- People often hit the `422` for schedules tasko-app can't keep.

---
Part of [Tasko](../README.md)
