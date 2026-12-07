---
title: How do I publish a Skill I wrote to Frely?
description: Publish a Skill folder as a new marketplace version with frely item publish.
applies_to: any
updated: 2026-12-07
site: cli
category: Account and API
order: 14
---

# How do I publish a Skill I wrote to Frely?

Run `frely item publish <folder>` in a terminal where you are signed in (`frely login`). The folder holds `SKILL.md` with `name` and `description` in its frontmatter. The command packs the folder, uploads it as a new version of the item `<your-username>/<slug>` and prints the version and the install command `frely item install <your-username>/<slug>`. The slug defaults to the `name` in `SKILL.md`; `--slug <slug>` sets another one (1-40 lowercase letters, digits or hyphens). Publishing the same slug again adds a new version, and an installed copy updates with `frely item update <folder>`.

Left out of the package: files and folders whose name starts with `.`, `skills-config` and `node_modules`. A symbolic link stops the command. The command checks the limits of an unlisted Skill before it uploads: at most 256 files, 256 KB per file and 1 MB in total. Any account can publish an unlisted Skill. A Skill you show on your profile page, put in a Team or list for everyone must fit 64 files, 64 KB per file, 128 KB in total and 256 KB zipped: a new version of such a Skill that is larger is refused, and so is changing an unlisted Skill that is larger to one of those levels (error `cloud_skill_too_large_to_list`); make it smaller, publish a new version, then change the level. `--premium <path>` marks a file, or a folder when the path ends in `/`, that only buyers with a pass receive; `SKILL.md` is always free. A new slug counts toward the number of Skills and Prompts you may hold: 100 on the Free plan, unlisted ones included, while a new version of an existing slug takes none. Who can see a Skill is a separate step: a new Skill is unlisted until you show it on your profile page (one item on the Free plan), put it in a Team or list it for everyone, and only those levels use a slot. When you reach the limit, unpublish a Skill you no longer need and delete it from the row menu in your Prompts and Skills list (it cannot be deleted while a buyer's pass is still running), or upgrade your plan. Frely scans the new version. Anyone who installs the Skill can read its free files, so keep secrets out of the folder.

Related: [Install a Frely Agent, Prompt or Skill](./install-agents-and-items.md) · [Commands](./commands.md)
