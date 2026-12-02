---
title: A project has exactly one owner, who hands ownership over before leaving; new members start as member
idea: tasko
lens: intelligence
kind: decision
status: draft
source: claude-opus-5.5 (claude-code)
evidence: weak
created: 2026-11-27
updated: 2026-12-01
inputs: ["./0010-adding-a-project-member-needs-no-invitation.md", "../hacker/project-and-member-build-tickets.md", "../assets/sqlite-schema.sql", "../assets/tasko-figcraft.figcraft"]
tags: [artifact, decision]
---

## Decision
- **Four roles.** Each project member has exactly one role: `owner`,
  `person-in-charge` (PIC), `member` or `viewer`. These are the values the
  `project_members.role` column already allows.
- **New members start as `member`.** The member picker can add one or many
  users. Anyone with an active account can be picked, from any division
  ([0010](./0010-adding-a-project-member-needs-no-invitation.md)). The
  schema default is already `member`.
- **Exactly one owner.** Making someone else the owner is a handover: they
  become `owner`, and the old owner becomes `member`. There is no second
  owner. This amends 0010, which allowed several owners and only asked
  for "at least one".
- **The owner cannot leave.** To leave, the owner first hands ownership
  to another member. Until then, the owner's own row has no "leave" and
  no role change. The member picker shows that row locked.

## Context
On 2026-11-27 the owner drew the create-project sheet and its members
picker in `tasko-figcraft.figcraft`. Each selected member has a role pill
(`members ! role-pill`). When asked, the owner answered in chat: "default
member; one owner only; you can't leave a project as a project owner. you
have to hand it over to other member to act as owner."

## What each lens said
- **Hound:** no user input.
- **Hipster:** these frames show it: `home ! create-project-sheet ! user-clicked ! members-sheet`
  and `... ! role-menu`. The owner's row has a lock instead of a tick, and
  its pill has no chevron. In the role menu, "Owner" carries the hint
  "Hands over ownership. You become Member."
- **Hacker:** no new column. The server has to make the handover one
  transaction: set the new owner, then demote the old one. "One owner"
  can be enforced with a partial unique index on
  `project_members(project_id) WHERE role = 'owner'`, or checked in the
  API. The [build tickets](../hacker/project-and-member-build-tickets.md)
  still say "at least one owner" and "unless they are the last owner".
  Those tickets need a spec update.
- **Hustler:** not consulted.

## Options rejected
- **Several owners (0010 as written).** Nobody can tell who is
  answerable for the project. With one owner, there is always a single
  person to ask.
- **The owner leaves and the server picks a new owner** (for example the
  PIC). That hands a project to someone who did not agree to it.
- **The owner can leave when another owner exists.** There is never
  another owner, so this case cannot happen.

## How we will know we were wrong
- Owners ask to share the role, for example two leads running one
  project together.
- Projects get stuck because the owner left the company and nobody can
  hand ownership over. That would need an admin override.
- Handovers by mistake: an owner picks "Owner" on someone's pill and
  loses the role with no confirm step.

## Amended 2026-12-01
The v2 team sheet shows a **viewer** role (the schema allows `viewer`). The
owner set it in chat: a viewer reads the project and **can comment**, but
cannot be assigned, change a task's status, submit a proof, edit, or add a
task. Owner and person in charge can give anyone the role, like any other
non-owner role.

---
Part of [Tasko](../README.md)
