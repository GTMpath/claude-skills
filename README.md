# Claude Skills

A small, working set of [Claude](https://claude.com) skills from Justin Holmes ([GTMPath](https://gtmpath.com)). These are the ones I actually reach for. Drop any of them into your own setup and they work the same across Claude Cowork, Claude Code, and the API.

## What's in here

**Skills** (`skills/`)

| Skill | What it does |
|---|---|
| `justin-voice` | Write in a specific human voice instead of generic AI. This one is mine, kept as a worked example of how a voice skill is built: a router plus reference files for tone, anti-AI-tells, and before/after calibration. Fork it and make it yours. |
| `clear-communications-v2` | Rate any message on clarity using the Pyramid Principle, then rewrite the opening to lead with the answer. |
| `skill-builder` | Turn a workflow you keep repeating into a proper skill of its own. The skill that makes skills. |
| `verify` | Adversarially pressure-test something you just built: parallel reviewers hunt bugs, security holes, and edge cases before you ship. |
| `dr-becky-kennedy` | Prep a hard conversation using Dr. Becky Kennedy's model: validate, then hold the boundary, with exact words. |

**Agents** (`agents/`)

| Agent | What it does |
|---|---|
| `session-closer` | Close out a work session cleanly: one dated log of what happened, to-dos carried forward, durable decisions filed where they belong. |

## How to install

**Claude Code / Cowork (personal):** copy a skill folder into `~/.claude/skills/`, and the agent into `~/.claude/agents/`.

```bash
cp -R skills/justin-voice ~/.claude/skills/
cp agents/session-closer.md ~/.claude/agents/
```

**A team repo:** check the skills into your project under `.claude/skills/` so everyone on the repo gets them.

Then just ask for one by name, for example: "use the clear-communications skill on this email," or "use skill-builder to make a skill for X."

## How a skill is built

Each skill is a folder with a `SKILL.md` (a short router with frontmatter that tells Claude when to load it) and optional reference files it pulls in only when needed. That is the whole trick: keep the router lean, push the depth into reference files. `skill-builder` walks you through building your own the same way.

## Notes

These started as personal tools, so adapt them. The voice skill in particular is meant to be forked into *your* voice, not used as-is. Nothing here contains secrets, keys, or client data.
