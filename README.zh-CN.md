# hkfg-skills

中文 | [English](README.md)

面向产品和工程工作流的个人 Agent Skills 仓库。

## 安装

使用开放的 `skills` CLI，将 `grill-feature` 全局安装到 Codex：

```sh
npx skills add https://github.com/wljQAQ/hkfg-skills --skill grill-feature -g -a codex
```

也可以让 CLI 交互式选择目标 Agent 和安装范围：

```sh
npx skills add https://github.com/wljQAQ/hkfg-skills --skill grill-feature
```

或者直接从 skill 目录安装：

```sh
npx skills add https://github.com/wljQAQ/hkfg-skills/tree/master/skills/grill-feature -g -a codex
```

Codex 安装完成后，需要重启 Agent，新的 skill 元信息才会被加载。

## Skills

| Skill | 作用 |
| --- | --- |
| `grill-feature` | 通过一次只问一个问题的方式，持续追问一个模糊的产品或工程功能，直到目标、MVP 范围、关键取舍和核心决策都足够清楚。 |

## 使用方式

当一个功能想法还不够清楚时，可以让 Agent 使用 `grill-feature`：

```text
Use grill-feature to help me shape this feature before we write a plan:
I want to add team-level permissions to the dashboard.
```

这个 skill 会一次只问一个问题；在有代码或文件上下文时，会优先阅读相关内容；它会主动给出更清晰的产品形态、更小的 MVP 切法和可行的技术方向。在关键决策没有收敛前，它不会直接写计划或修改文件，除非你明确要求把讨论结果写回去。

## 仓库结构

```text
skills/
  grill-feature/
    SKILL.md
```

每个 skill 都是一个包含 `SKILL.md` 的目录。`SKILL.md` 需要包含 YAML frontmatter：

```yaml
---
name: skill-name
description: What the skill does and when an agent should use it.
---
```

## 授权与来源

`grill-feature` 改写自 Matt Pocock 的 `grill-me` skill：

https://github.com/mattpocock/skills/blob/main/skills/productivity/grill-me/SKILL.md

本仓库使用 MIT License。原始 `grill-me` skill 同样使用 MIT License。
