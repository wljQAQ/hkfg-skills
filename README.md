# hkfg-skills

[中文](README.zh-CN.md) | English

Personal agent skills for product and engineering workflows.

## Install

Install `grill-feature` globally for Codex with the open `skills` CLI:

```sh
npx skills add https://github.com/wljQAQ/hkfg-skills --skill grill-feature -g -a codex
```

Or let the CLI prompt for target agents and scope:

```sh
npx skills add https://github.com/wljQAQ/hkfg-skills --skill grill-feature
```

You can also install it directly from the skill folder:

```sh
npx skills add https://github.com/wljQAQ/hkfg-skills/tree/master/skills/grill-feature -g -a codex
```

For Codex, restart the agent after installation so the new skill metadata is loaded.

## Skills

| Skill | What it does |
| --- | --- |
| `grill-feature` | Pressure-tests a vague product or engineering feature through one-question-at-a-time interviewing until goals, MVP scope, tradeoffs, and key decisions are clear. |

## Usage

Ask your agent to use `grill-feature` when a feature idea is still fuzzy:

```text
Use grill-feature to help me shape this feature before we write a plan:
I want to add team-level permissions to the dashboard.
```

The skill is designed to ask one question at a time, inspect referenced code or files when useful, recommend sharper product and technical directions, and avoid writing plans or changing files until the discussion has settled the important decisions.

## Repository Layout

```text
skills/
  grill-feature/
    SKILL.md
```

Each skill is a directory containing a `SKILL.md` file with YAML frontmatter:

```yaml
---
name: skill-name
description: What the skill does and when an agent should use it.
---
```

## License and Attribution

`grill-feature` is adapted from Matt Pocock's `grill-me` skill:

https://github.com/mattpocock/skills/blob/main/skills/productivity/grill-me/SKILL.md

This repository is MIT licensed. The original `grill-me` skill is also MIT licensed.
