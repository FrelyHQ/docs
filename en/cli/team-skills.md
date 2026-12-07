---
title: How do I make a Skill required for my Team?
description: Require a Skill for a Team so members' computers install it and keep it up to date, and how a member opts out.
applies_to: any
updated: 2026-12-07
site: cli
category: Account and API
order: 15
---

# How do I make a Skill required for my Team?

A Team owner, or a member who was given the Skill management permission (`team.skill.manage`), can require a Skill for the Team. Every member's computer that runs the Frely background service then installs the Skill and keeps it up to date, without a command from the member.

1. Publish the Skill and open it to the Team: set its level to the Team in the Web console (Prompts and Skills, the Skill's level). Only a published Skill that is open to that Team can be required.
2. Open the Team page in the Web console and choose the Skills tab. Each Skill open to the Team is a row with a Required switch and a Version menu.
3. Turn Required on. Version "Latest" follows every new version the author publishes. Choose a number (for example v3) to lock the Team on that version: members get exactly that version, and a new version does not reach them until you change the menu.

From a terminal you can do the same with `frely api call teams.skills.list`, `teams.skills.require` (`{"teamId":"<id>","skill":"<username>/<name>","version":3}`, `version` is optional) and `teams.skills.unrequire`.

On a member's computer, the background service checks every 10 minutes, and `frely item update` with no folder checks at once. For each required Skill:

| Situation | What happens |
| --- | --- |
| Not installed | It is installed in `~/.agents/skills`, and linked into the other agents installed on the computer, like `frely item install`. |
| Installed at another version | An unedited folder is updated (or set back, for a locked version). A folder you edited is left as it is. |
| The paid part needs a pass you do not hold | The Skill is skipped. `frely item status <username>/<name>` shows why. |
| You removed it with `frely item remove` | It stays off. Install it again by hand and the Team keeps it up to date again. |
| The Team stops requiring it | The folder stays installed; it only stops following the Team. |
| The computer is offline or signed out | Nothing happens, and the next check tries again. |

`frely item status <username>/<name>` shows "Required by team <name> (v<N>)" for a required Skill. Members without the permission can read the list in the Skills tab but cannot change it. Restart your agent after a Skill is installed so it rescans its Skills.

Related: [How do I publish a Skill I wrote to Frely?](./publish-a-skill.md) · [Install a Frely Agent, Prompt or Skill](./install-agents-and-items.md)
