---
title: Sign-in is by NIK, and changing the email verifies the new address instead of signing you out
idea: tasko
lens: intelligence
kind: decision
status: draft
source: claude-sonnet-5.5 (claude-code)
evidence: none
created: 2026-12-21
updated: 2026-12-21
inputs: ["./0031-email-can-change-no-gantt-recurring-stop-in-menu.md", "./0039-photos-show-where-set-email-change-signs-out-one-division.md"]
tags: [artifact, decision]
---

## Decision
The owner settled this in chat on 2026-12-21.

- **People sign in with NIK and password, not email.** This replaces "email
  is also the login" in
  [0031](./0031-email-can-change-no-gantt-recurring-stop-in-menu.md).
- **A new email is verified by a 6-digit code, and you stay signed in.** The
  code expires in 10 minutes and can be resent after 60 seconds. The old
  address stays in use until then. This replaces item 2 of
  [0039](./0039-photos-show-where-set-email-change-signs-out-one-division.md).

Email stays editable and unique. Password reset codes are sent to it. The
rest of 0031 and 0039 still holds.

## Context
While the lo-fi wireframes were being completed, the app was found to sign in
by email, and the wireframes by NIK. The owner said NIK applies. Signing out
on an email change only made sense while email was the login.

Not built yet: tasko-go holds no NIK on a user and logs in by email, and the
app's login field reads EMAIL.

## What each lens said
- **Hound:** not consulted.
- **Hipster:** the `auth ! login` frame already asks for a NIK.
- **Hacker:** users need a unique NIK; login changes; the email change needs a
  code to be sent and checked.
- **Hustler:** not consulted.

## Options rejected
- **Sign in by email (as built).**
- **Keep signing out on an email change:** the login no longer changes with it.

## How we will know we were wrong
- People do not know their NIK when they try to sign in.

---
Part of [Tasko](../README.md)
