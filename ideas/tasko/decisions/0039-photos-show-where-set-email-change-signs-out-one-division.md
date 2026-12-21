---
title: A user's photo shows wherever their initial would, changing the email signs you out, and a user is in one division
idea: tasko
lens: intelligence
kind: decision
status: adopted
source: claude-opus-5.5 (claude-code)
evidence: none
created: 2026-12-03
updated: 2026-12-03
inputs: ["../hacker/v2-f2-account-and-appearance-tickets.md", "./0031-email-can-change-no-gantt-recurring-stop-in-menu.md", "../assets/tasko-figcraft.figcraft"]
tags: [artifact, decision]
---

> **Partly superseded** on 2026-12-21 by [0045](./0045-sign-in-is-by-nik-and-an-email-change-no-longer-signs-you-out.md): item 2 no longer holds; a new email is verified by code and does not sign you out. Items 1 and 3 still hold.

## Decision
The owner settled F2's three open questions in chat on 2026-12-03:

1. **The initial is the default; a photo replaces it wherever it is set.**
   Every avatar (task rows, members, comments, notifications, the nav bar,
   Edit profile) shows the user's photo if they have one, else their
   initial. So every user payload carries `avatar`.
2. **Changing the email signs you out.** After a successful change, the
   session ends and the app returns to login, where you sign in again with
   the new email and your password. A change of name alone keeps the
   session.
3. **For now, a user is in one division.** The app shows that one role
   and division ("Manager @IT") and is not built for more.

## Context
F2's ticket note left three questions: the frames draw a photo only on Edit
profile and the nav bar; Edit profile has no password field, though the
email is also the login (0031); and the role pill names a single division.

## What each lens said
- **Hound:** not consulted.
- **Hipster:** a photo that shows in some places and not others looks like
  a bug; logging in again confirms the new email works.
- **Hacker:** asking for the password by logging in again needs no new
  field or route; ending the session also ends any other device's, so an
  old token can't follow the old address. One division keeps the role
  pill and the seed simple.
- **Hustler:** not consulted.

## Options rejected
- **Photo only on your own screens:** other people's initials would stay
  where their photo exists.
- **A password field on Edit profile:** not in the frame; logging in again
  asks for it anyway.
- **Listing every division's role:** no one needs it yet.

## How we will know we were wrong
- People are surprised to be signed out after changing their email, or
  expect to stay signed in on other devices.
- A team needs someone to lead two divisions.

---
Part of [Tasko](../README.md)
