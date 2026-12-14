---
layout: single
ref: come-scrivere-agent-skill
title: "How to write an Agent Skill your agent will actually use: a SKILL.md guide"
date: 2026-12-14
permalink: /en/blog/agents-and-skills/how-to-write-an-agent-skill/
excerpt: "A skill is a folder with a SKILL.md file. It works with Claude Code, Codex, Cursor and Copilot. The format rules, where to put it, and the mistakes that make it useless."
categories:
  - Agents and skills
tr: tradotto
tr_hash: 1y2eow9
---

An **Agent Skill** is a folder containing a `SKILL.md` file: reusable instructions for one kind of job, which the agent loads only when needed. The same format is read by Claude Code, OpenAI Codex, Cursor, GitHub Copilot and VS Code, and the number of guides has exploded in recent weeks. This is the short version, with the rules that matter.

## The format

`SKILL.md` starts with a YAML block and continues with instructions in Markdown.

```
---
name: code-review
description: Reviews code and pull requests. Use it when the user asks to "review this code", "check the PR" or hunt for bugs. Does not modify the code.
---

# Code review

1. Read the changed files.
2. Go through every item in references/checklist.md.
3. Answer with a list ordered by severity.
4. Do not report anything you did not verify in the code.
```

The rules of the specification:

- **name**: 1 to 64 characters, lowercase letters, numbers and single hyphens only, equal to the folder name.
- **description**: 1 to 1,024 characters. It must say **what it does and when to use it**.
- Optional fields: `license`, `compatibility`, `metadata` and `allowed-tools` (experimental, with support that varies by agent).
- Optional folders next to the file: `scripts/`, `references/`, `assets/`.

## Where to put it

| Tool | Project folder | How you call it |
|---|---|---|
| Claude Code | `.claude/skills/<name>/SKILL.md` (personal: `~/.claude/skills/`) | `/name` |
| Codex | `.agents/skills/<name>/SKILL.md` | `$name` |
| Cursor | `.cursor/skills/` and `.agents/skills/` | `/name` |

To share a skill across tools, keep it in `.agents/skills/` and create a symlink in `.claude/skills/`.

## Five rules to make it trigger

1. **Write the description for the agent, not for people.** The agent picks a skill by matching your request against descriptions. "Helps with reports" never fires; "Generates the weekly report from the CSV data when the user asks for the sales report" does.
2. **Use the phrases users really type**, in their language, and put them first: Claude Code cuts description and `when_to_use` at 1,536 characters in the skill listing.
3. **Keep the body short.** Under 500 lines (recommended by the spec and Claude Code's docs); some guides suggest even less. Long tables and templates go in `references/`, linked one level deep.
4. **Deterministic steps are scripts.** Put in `scripts/` whatever must always give the same result, and test it outside the agent.
5. **Test on a real task** and check that the skill fires when it should and not when it shouldn't.

## Skill or AGENTS.md?

`AGENTS.md` is always loaded and tells the agent how to work in the project: commands, conventions, rules. A skill loads only when the request matches, which keeps context usage low.

## Security

A skill is code and instructions your agent will execute. Treat third-party ones like a dependency: read them before installing and check the scripts.

## Sources

- [Flavio Copes: How to write an Agent Skill](https://flaviocopes.com/agent-skills/)
- [Mote: adding skills to Claude Code and Codex](https://www.getmote.md/guides/claude-code-skills)
- [TypeFire: SKILL.md explained](https://typefire.app/blog/skill-md-agent-skills)
- [NxDev: a skill that works everywhere](https://nxdevsolutions.com/blog/agent-skills-guide-skill-md)
