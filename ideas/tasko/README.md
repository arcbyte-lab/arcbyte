---
title: Tasko
idea: tasko
stage: project
repo: [https://github.com/arcbyte-lab/tasko-flutter, https://github.com/arcbyte-lab/tasko-cloudflare, https://github.com/arcbyte-lab/tasko-go]
lens: intelligence
kind: brief
status: draft
source: claude-opus-5.5 (claude-code)
evidence: none
created: 2026-10-05
updated: 2026-12-18
tags: [anchor]
---

# Tasko

> The anchor note. The only note here that must stay current. Blank sections are
> blank on purpose — nobody has answered them yet. Do not fill them with guesses.

## Stage
`stage: project`. Code lives at
[github.com/arcbyte-lab/tasko-flutter](https://github.com/arcbyte-lab/tasko-flutter),
separate from this repo. The owner promoted it on 2026-10-07; see
[0006](./decisions/0006-promote-tasko-to-project.md). The server API is a
second repo,
[github.com/arcbyte-lab/tasko-cloudflare](https://github.com/arcbyte-lab/tasko-cloudflare),
checked out locally at `~/Projects/Dev/tasko-cloudflare`: Hono on Cloudflare
Workers with D1, every route built and deployed at
`https://tasko-cloudflare.vidtandjung.workers.dev` ([as built](./hacker/tasko-cloudflare-as-built.md)).
The live database holds the seed test data, not real users yet. A third repo,
[github.com/arcbyte-lab/tasko-go](https://github.com/arcbyte-lab/tasko-go),
checked out locally at `~/Projects/Dev/tasko-go`, took over the
API from tasko-cloudflare. Every route is ported and the app runs on it
locally; hosting is not chosen. See the
[migration plan](./hacker/tasko-go-migration-plan.md). v1 and v2
live on their own branches, `v.1` and `v.2`, in both repos
([0032](./decisions/0032-v1-and-v2-live-on-their-own-branches.md)); only v2 is
being built.

## One line


## The problem


## Current bet


## Status by lens
- **Hound:** not started
- **Hipster:** the owner's [home wireframe](./hipster/home-screen-wireframe.md) settles the tabs ([0002](./decisions/0002-tabs-are-workspaces-then-projects.md)) and the calendar ([0003](./decisions/0003-calendar-is-a-due-date-heatmap-that-filters.md)), redrawn after the iPhone Calendar app in [0016](./decisions/0016-calendar-follows-the-iphone-calendar.md). A "my tasks" tab gathers the user's own tasks and reviews ([0017](./decisions/0017-a-my-tasks-tab-gathers-the-users-tasks.md)), drawn as H10. The task row and Task Detail are not drawn yet; [Santian's screens in a team app](./hipster/santian-screens-in-a-team-app.md) is the starting proposal. The [lofi mockup tickets](./hipster/lofi-mockup-tickets-for-pen-dev.md) were drawn in pen.dev, and the [hifi mockup tickets](./hipster/hifi-mockup-tickets-for-pen-dev.md) restyle them with `modern-minimal.css`. The project and member screens were drawn into the hifi file after they were built (H7), with no lofi step. The repeating view (H8) and the activity log (H9) were drawn the same way. That pen.dev file, `pencil-new.pen`, is frozen: design work moved to FigCraft ([0025](./decisions/0025-design-work-moves-from-pen-dev-to-figcraft.md)), in `assets/tasko-figcraft.figcraft`. **v2** is every frame on its Frames v.2 page, and the frames win over older notes ([0027](./decisions/0027-v2-is-every-frame-on-frames-v2.md)); the frames were redrawn to match the build on 2026-12-07. **v2 web:** Home, Workbench and Recurring are drawn at 1440 and 840 ([checkpoint](./hipster/web-frames-keep-the-look-take-m3-layout.md)).
- **Hacker:** **v2:** planned ground up ([plan](./hacker/v2-plan-builds-ground-up.md), [stock-take](./hacker/v2-stock-take-reshape-not-rewrite.md), [domain model](./hacker/v2-domain-model.md)), then built feature by feature, F1–F8. All eight are built on `v.2` and staging was deployed on 2026-12-07, without the profile photo (v2-A10, B13) and image and file proofs (v2-A18, B24), which were then built on tasko-go. Next: proofs and discussion attachments in Google Drive ([0042](./decisions/0042-proofs-and-discussion-files-live-in-google-drive.md), [tickets](./hacker/v2-drive-files-tickets.md)). **v1, for the record:** schema adopted ([0001](./decisions/0001-adopt-sqlite-schema-over-schema-zero.md)). Santian's behaviour mapped onto it: concepts and missing columns, and the rules that break in a team app. v1 defaults set ([0005](./decisions/0005-v1-build-defaults.md)): Flutter + Cubit, online only. The app is described in [as built](./hacker/flutter-app-as-built.md), the server API in `tasko-cloudflare` ([as built](./hacker/tasko-cloudflare-as-built.md)); the rules settled while reviewing it, including "a proof is a link", are in [0007](./decisions/0007-server-rules-settled-in-the-api-review.md). "Start working" is allowed by [0008](./decisions/0008-start-working-moves-a-task-to-in-progress.md). Workspace tasks repeat, Santian-style ([0009](./decisions/0009-workspace-tasks-repeat-on-completion.md)). Projects and members: add people directly, no invitation ([0010](./decisions/0010-adding-a-project-member-needs-no-invitation.md); [build tickets](./hacker/project-and-member-build-tickets.md)). "New project" moved to the end of the tab strip ([0011](./decisions/0011-new-project-sits-at-the-end-of-the-tab-strip.md)). Only division leads set up repeats, from a "repeating" view ([0012](./decisions/0012-division-leads-run-repeats-from-a-repeating-view.md); [build tickets](./hacker/repeating-view-build-tickets.md)). Ended repeats stay until deleted ([0013](./decisions/0013-ended-repeats-stay-until-deleted.md)). Tasks, projects, divisions and users each get an activity log, opened by leads ([0014](./decisions/0014-activity-logs-for-task-project-division-and-user.md); [build tickets](./hacker/activity-log-build-tickets.md)). **Build status:** the open issues and PRs in [tasko-cloudflare](https://github.com/arcbyte-lab/tasko-cloudflare/issues) and [tasko-flutter](https://github.com/arcbyte-lab/tasko-flutter/issues) ([0015](./decisions/0015-github-holds-ticket-status-arcbyte-holds-the-why.md)).
- **Hustler:** not started

## Next question to answer

Every v2 feature's open questions are settled (the reviewer by
[0040](./decisions/0040-a-task-is-reviewed-by-its-creator-or-the-managers-of-its-place.md)).
What is left is moving proofs and discussion attachments to Google Drive
([0042](./decisions/0042-proofs-and-discussion-files-live-in-google-drive.md)). Its
questions are settled. What comes after v2 has not been asked yet.


## Artifacts

**Hipster**
- [Home screen wireframe](./hipster/home-screen-wireframe.md) — header, monthly due-date calendar, workspace and project tabs
- [Santian's screens in a team app](./hipster/santian-screens-in-a-team-app.md) — what each screen keeps and adds
- [Lofi mockup tickets for pen.dev](./hipster/lofi-mockup-tickets-for-pen-dev.md) — 13 prompts that draw every blueprint screen in `pencil-new.pen`
- [Hifi mockup tickets for pen.dev](./hipster/hifi-mockup-tickets-for-pen-dev.md) — 7 prompts that restyle the lofi frames with `modern-minimal.css`, plus H7–H8 drawn directly
- [Calendar revamp, iPhone style](./hipster/calendar-revamp-iphone-style.md) — dots instead of heatmap squares, a week strip when a day is picked, task titles in full screen
- [Calendar spec](./hipster/calendar-spec.md) — the calendar as built: rings, a 6 week month, full screen; "Pulse panel" is now "Calendar"
- [Search bar and context pills](./hipster/search-and-context-pills-spec.md) — the restyled section under the calendar on Home, and how My Workspace gets it
- [v2 web frames, checkpoint](./hipster/web-frames-keep-the-look-take-m3-layout.md) — sizes, how mobile maps to web, the 12 frames drawn and what is left
- [The My Workbench card grows into its page](./hipster/workbench-card-grows-into-its-page.md) — the container transform: timing, colors, special cases, prototype

**Hacker**
- [Build ticket conventions](./hacker/build-ticket-conventions.md) — three kinds of build ticket: domain-model, handler (build and listener) and assembler
- [v2 frames build phases](./hacker/v2-frames-build-phases.md) — seven phases to build Frames v.2 of tasko-figcraft, A19–A29 and B30–B66 in SA/HB/HL/AS form
- [v2 plan, ground up](./hacker/v2-plan-builds-ground-up.md) — a foundation phase, then each feature data → logic → presentation; v2-A/v2-B IDs with a Needs line and a pickup check
- [v2 stock-take](./hacker/v2-stock-take-reshape-not-rewrite.md) — reshape, not rewrite: the data and logic floors hold (API 218 tests, app 239); gaps, seed and v1 leftovers to do; a reviewer needs a decision
- [v2 domain model (v2-A1)](./hacker/v2-domain-model.md) — 14 entities, the rules every floor follows, and the gaps: proof kind, recurring schedule, project edit and cancel
- [v2 F1 tickets: Home and My Workbench](./hacker/v2-f1-home-and-workbench-tickets.md) — v2-A6–A8, B8–B11: home variants, /tabs without cancelled projects, notification targets, the build and listeners on the fixture, the screens and the notifications sheet
- [v2 F2 tickets: Account and appearance](./hacker/v2-f2-account-and-appearance-tickets.md) — v2-A9–A10, B12–B15: `PATCH /me` for name and email, a profile photo in R2, saving and the photo, My Account and Appearance against their frames, and the Edit profile page
- [v2 F3 tickets: Projects](./hacker/v2-f3-projects-tickets.md) — v2-A11–A14, B16–B20: project variants, one owner and members at create, edit and Info, duplicate and cancel with a read-only cancelled project, then create, the project menu, the team, and their sheets
- [v2 F4 tickets: Create task](./hacker/v2-f4-create-task-tickets.md) — v2-A15, B21–B22: a proof rule on create and reviewing per 0040, the create sheet's cubit, and the create menu and sheet against their frames
- [v2 F5 tickets: Task detail, sub-tasks and proofs](./hacker/v2-f5-task-detail-tickets.md) — v2-A16–A18, B23–B27: detail variants, submissions and the proof rule in edit, image and file proofs in R2, the detail's flow, those proofs in the app, and the detail, edit mode and its sheets against their frames
- [v2 F6 tickets: Discussion, text only](./hacker/v2-f6-discussion-tickets.md) — v2-A19, A20, B28, B29: discussion variants, a read-only flag for a cancelled project's tasks, Discussion on the fixture, and the list and conversation against their frames
- [v2 F7 tickets: Media and the image viewer](./hacker/v2-f7-media-tickets.md) — v2-A21, B30, B31: Media variants with sample files in the local R2, Media on the fixture, and the folders, files and viewer against their frames
- [v2 F8 tickets: Recurring](./hacker/v2-f8-recurring-tickets.md) — v2-A22–A25, B32–B34: move repeat to schedules (0024), recurring variants, the schedule routes and the cron, Recurring on the fixture, and the list, sheets, detail and menu against their frames
- [Moving the API to tasko-go](./hacker/tasko-go-migration-plan.md) — same routes and JSON, Fiber v3 and MySQL, run locally; v2-A26–A34: foundation, seed, routes in F-order with their tests ported, then cutover
- [v2 Drive files tickets](./hacker/v2-drive-files-tickets.md) — v2-A35–A39, B35, B36: file rules, the Drive store, proofs in it, comments with files, variants, then the app's logic and the conversation with images
- [tasko-app serves tasko-go's API at /api/v2](./hacker/tasko-app-api-v2-plan.md) — the Laravel web app answers the v2 app's routes too, tasko-go's rules win, additive migrations, a contract check run against both; v2-A42–A51
- [Santian's concepts mapped onto Tasko's schema](./hacker/santian-concepts-mapped-to-tasko-schema.md) — what fits, what has no column (List, star, reminder)
- [Santian's rules that change in a team app](./hacker/santian-rules-that-change-in-a-team-app.md) — completion, repeat, undo, notifications, permissions
- [v1 home build tickets](./hacker/v1-home-build-tickets.md) — B0–B6: home screen and checkbox, Flutter + Cubit on a fake API
- [Flutter app, as built](./hacker/flutter-app-as-built.md) — screens, Cubits, the fake API seam, folders
- [Choices to confirm](./hacker/build-choices-to-confirm.md) — calls made while building, and the placeholders still open
- [Tasko API, as built](./hacker/tasko-cloudflare-as-built.md) — Hono + D1 on Workers, 27 routes, deployed; what the app must change to use it
- [Project and member build tickets](./hacker/project-and-member-build-tickets.md) — A9–A12 and B7–B10: create a project, add people directly with no invitation step
- [Repeating view build tickets](./hacker/repeating-view-build-tickets.md) — A13–A15 and B11–B13: leads list, follow, change, create, stop and delete repeating tasks
- [Activity log build tickets](./hacker/activity-log-build-tickets.md) — A16–A18 and B14–B15: write every team action, read it as task, project, division and user logs
- [Calendar revamp build tickets](./hacker/calendar-revamp-build-tickets.md) — B16–B17: a tap always selects, "Today" selects today, week strip, dots and full-screen titles; no API change
- [My tasks build tickets](./hacker/my-tasks-build-tickets.md) — B18–B19: a first tab gathering the user's tasks and reviews, and a tab picker to create from it; no API change
- [Detail tabs and workload strip build tickets](./hacker/detail-tabs-and-workload-strip-build-tickets.md) — B20–B21: detail tabs with quick actions, and the workload strip on home; no API change
- [Rails, edit mode, Media and Discussion build tickets](./hacker/rails-edit-mode-media-and-discussion-build-tickets.md) — A3–A6 and B23–B27: what is left of H13 after the rails and proofs sheet: edit mode, archive, Media, Discussion and the My Workspace pull

## Decisions
- [0001 — Adopt sqlite-schema.sql over schema-zero](./decisions/0001-adopt-sqlite-schema-over-schema-zero.md)
- [0002 — Tabs are workspaces, then projects; each task in exactly one tab](./decisions/0002-tabs-are-workspaces-then-projects.md) — 2026-10-06 (draft, owner approved in chat)
- [0003 — The calendar is a due-date heatmap that filters the list](./decisions/0003-calendar-is-a-due-date-heatmap-that-filters.md) — 2026-10-06 (draft, owner approved in chat)
- [0004 — The checkbox goes to review only when needed, otherwise done](./decisions/0004-checkbox-goes-to-review-only-when-needed.md) — 2026-10-06 (draft, owner approved in chat)
- [0005 — v1 build defaults](./decisions/0005-v1-build-defaults.md) — 2026-10-07 (draft, owner said "take your defaults" in chat)
- [0006 — Promote Tasko to project](./decisions/0006-promote-tasko-to-project.md) — 2026-10-07 (draft, owner changed `stage` by hand)
- [0007 — Server rules settled in the API review](./decisions/0007-server-rules-settled-in-the-api-review.md) — 2026-10-09 (draft, owner chose proof-as-link and no Laravel; accepted the rest in chat)
- [0008 — "Start working" moves a task to in progress](./decisions/0008-start-working-moves-a-task-to-in-progress.md) — 2026-10-09 (draft, owner chose to allow it on the server)
- [0009 — Workspace tasks repeat the Santian way](./decisions/0009-workspace-tasks-repeat-on-completion.md) — 2026-10-14 (draft, owner asked for it in chat)
- [0010 — Adding a project member needs no invitation](./decisions/0010-adding-a-project-member-needs-no-invitation.md) — 2026-10-14 (draft, owner said "yes to both" in chat)
- [0011 — "New project" sits at the end of the tab strip](./decisions/0011-new-project-sits-at-the-end-of-the-tab-strip.md) — 2026-10-19 (draft, owner chose it in chat)
- [0012 — Division leads run repeats from a "repeating" view](./decisions/0012-division-leads-run-repeats-from-a-repeating-view.md) — 2026-10-19 (draft, owner asked for it in chat)
- [0013 — An ended repeat stays until a lead deletes it](./decisions/0013-ended-repeats-stay-until-deleted.md) — 2026-10-19 (draft, owner asked for it in chat)
- [0014 — Tasks, projects, divisions and users each get an activity log](./decisions/0014-activity-logs-for-task-project-division-and-user.md) — 2026-10-20 (draft, owner chose scope and access in chat)
- [0015 — GitHub holds ticket status; Arcbyte holds the spec and the why](./decisions/0015-github-holds-ticket-status-arcbyte-holds-the-why.md) — 2026-10-27 (adopted by the owner in chat)
- [0016 — The home calendar follows the iPhone Calendar app](./decisions/0016-calendar-follows-the-iphone-calendar.md) — 2026-10-29 (draft, owner answered the open points in chat)
- [0017 — A "my tasks" tab gathers the user's tasks and reviews from every tab](./decisions/0017-a-my-tasks-tab-gathers-the-users-tasks.md) — 2026-10-29 (draft, owner chose reviews, opening on it, and the name in chat)
- [0018 — Detail edit saves with a button; assignees cannot edit the due date; the strip counts all my tasks; archive is the backend's call; every proof listed; Media and Discussion deferred](./decisions/0018-detail-edit-saves-explicitly-and-the-strip-counts-all-my-tasks.md) — 2026-11-10 (draft, settles the H12/H13 open questions)
- [0019 — Archiving a task reuses cancelled_date; Media files live in Cloudflare R2](./decisions/0019-archiving-a-task-reuses-cancelled-date-and-media-files-live-in-r2.md) — 2026-11-10 (draft, unblocks A3 and A5)
- [0020 — "My tasks" moves to My Workspace, pulled down from home; the Actions rail follows it](./decisions/0020-my-tasks-moves-to-my-workspace-pulled-down-from-home.md) — 2026-11-10 (draft, amends 0017)
- [0021 — Calendar days are rings, not dots; the month is 6 weeks tall; the full screen shows every task](./decisions/0021-calendar-days-are-rings-not-dots.md) — 2026-11-10 (draft, amends 0016)
- [0022 — A task is moved on in Task Detail, not by a checkbox in the list](./decisions/0022-a-task-is-moved-on-in-task-detail-not-by-a-list-checkbox.md) — 2026-11-10 (draft, amends 0004)
- [0023 — A project has exactly one owner, who hands ownership over before leaving; new members start as member](./decisions/0023-a-project-has-exactly-one-owner-who-hands-it-over-to-leave.md) — 2026-11-27 (draft, owner set the rules in chat; amends 0010)
- [0024 — A recurring task is a schedule that creates each task on its date, whether or not the last one is done](./decisions/0024-recurring-tasks-run-on-a-schedule.md) — 2026-11-30 (adopted 2026-12-01, amended with pause, days 1–28 and everyone sees the list; replaces 0009, changes 0012/0013 storage)
- [0025 — Design work moves from pen.dev to FigCraft; pencil-new.pen is frozen](./decisions/0025-design-work-moves-from-pen-dev-to-figcraft.md) — 2026-11-30 (draft, owner said so in chat)
- [0026 — Tapping an image in Media or Discussion opens an in-app viewer with a swipe-up info sheet; documents still open outside](./decisions/0026-tapping-an-image-in-media-opens-an-in-app-viewer.md) — 2026-11-30 (draft, owner chose it in chat; replaces the H13 browser rule)
- [0027 — v2 is every frame on the Frames v.2 page; the frames win over older notes](./decisions/0027-v2-is-every-frame-on-frames-v2.md) — 2026-12-01 (draft, owner chose scope, both themes and "frames win" in chat)
- [0028 — Sub-tasks follow the full task flow in the normal task detail; the parent waits for all of them](./decisions/0028-sub-tasks-follow-the-full-task-flow.md) — 2026-12-01 (draft, owner chose each rule in chat)
- [0029 — Cloning a project copies its live tasks fresh with no dates; only the owner cancels, which freezes it and takes it off home](./decisions/0029-clone-and-cancel-a-project.md) — 2026-12-01 (draft, owner chose each rule in chat; reopen stays in the web app)
- [0030 — v2 keeps archive, not delete, in task detail; a proof can be an image, a file or a link](./decisions/0030-v2-keeps-archive-and-proofs-can-be-files.md) — 2026-12-01 (draft, owner chose both in chat; amends 0007, frame fixed in FigCraft)
- [0031 — Email can be changed; no Gantt in v2; a recurring task is stopped from its "…" menu](./decisions/0031-email-can-change-no-gantt-recurring-stop-in-menu.md) — 2026-12-01 (draft, owner settled all three in chat; FigCraft updated); partly superseded by 0045
- [0032 — v1 and v2 live on their own branches, v.1 and v.2, in tasko-flutter and tasko-cloudflare](./decisions/0032-v1-and-v2-live-on-their-own-branches.md) — 2026-12-02 (draft, owner chose it in chat; v2 PRs target v.2)
- [0033 — Home's chips are All Tasks and one per project; All Tasks is every team task you can see](./decisions/0033-home-shows-all-tasks-and-a-chip-per-project.md) — 2026-12-02 (adopted)
- [0034 — The mobile app shows no activity log; it keeps notifications only](./decisions/0034-the-mobile-app-shows-no-activity-log.md) — 2026-12-02 (adopted; amends 0014 for the mobile app)
- ~~[0035 — Discussion is text only; comments carry no photos or files](./decisions/0035-discussion-is-text-only.md)~~ — 2026-12-02, superseded by 0042 on 2026-12-14
- ~~[0036 — A task that needs proof has one named reviewer, picked from its members](./decisions/0036-a-task-that-needs-proof-has-one-named-reviewer.md)~~ — 2026-12-03, superseded by 0040 on 2026-12-04
- [0037 — A forced password change has no way back but Log out](./decisions/0037-a-forced-password-change-has-no-way-back-but-log-out.md) — 2026-12-03 (owner chose it in chat while v2-B7 was built; the frames draw only the page from Account)
- [0038 — Notifications open as a sheet from the bell, drawn from the old activity sheet; a row opens what it is about](./decisions/0038-notifications-open-as-a-sheet-from-the-bell.md) — 2026-12-03 (owner chose all three in chat; the activity sheet frame becomes the notifications frame)
- [0039 — A user's photo shows wherever their initial would, changing the email signs you out, and a user is in one division](./decisions/0039-photos-show-where-set-email-change-signs-out-one-division.md) — 2026-12-03 (owner settled F2's three open questions in chat); partly superseded by 0045
- [0040 — A task that needs proof is reviewed by its creator or the managers of where it lives; the first decision counts](./decisions/0040-a-task-is-reviewed-by-its-creator-or-the-managers-of-its-place.md) — 2026-12-04 (owner, settling F4; replaces 0036)
- [0041 — A recurring task is paused and started from its "…" menu; Start keeps a task already ahead](./decisions/0041-pause-and-start-a-recurring-task-from-its-menu.md) — 2026-12-07 (owner, settling F8; extends 0024)
- [0042 — Proofs and discussion files live in Google Drive, and a comment can carry files](./decisions/0042-proofs-and-discussion-files-live-in-google-drive.md) — 2026-12-14 (draft, owner chose Drive, comment files and the service account in chat; replaces 0035, and R2 in 0019 and 0030)
- [0043 — Where the app and the web behave differently in tasko-app, and which side wins](./decisions/0043-where-the-app-and-the-web-differ-in-tasko-app.md) — 2026-12-16 (draft, owner settled in chat; app files shared like the web's, overriding 0042 for tasko-app)
- [0044 — A task row starts with its state, not its person, at every width](./decisions/0044-a-task-row-starts-with-its-state-not-its-person.md) — 2026-12-18 (draft, owner settled it in chat)
- [0045 — Sign-in is by NIK, and changing the email verifies the new address instead of signing you out](./decisions/0045-sign-in-is-by-nik-and-an-email-change-no-longer-signs-you-out.md) — 2026-12-21 (draft, owner settled in chat; replaces parts of 0031 and 0039; not built)
