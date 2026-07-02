# Skill Builder Reference

Full spec for building a skill, distilled from Anthropic's "Complete Guide to Building Skills for Claude" and the Claude Code skills engineering post.

## What a skill is

A folder Claude discovers and loads on demand:

```text
your-skill-name/
  SKILL.md          # Required. Instructions in Markdown with YAML frontmatter.
  scripts/          # Optional. Executable code (Python, Bash) Claude runs.
  references/       # Optional. Docs loaded only when needed.
  assets/           # Optional. Templates, fonts, icons used in output.
```

Skills are portable: the same folder works across Claude.ai, Claude Code, Cowork, and the API without modification.

## Progressive disclosure (why skills are cheap)

Three levels, loaded only as needed:

1. **Frontmatter (always loaded):** the `name` + `description`. Just enough for Claude to know when to reach for the skill.
2. **SKILL.md body (loaded when the skill fires):** the full instructions and steps.
3. **Linked files (loaded on demand):** `references/`, `scripts/`, `assets/` that Claude opens only for the situation that needs them.

This is what keeps token usage low while the skill still carries deep expertise. Keep SKILL.md lean and let level 3 hold the weight.

## Frontmatter: the most important part

```yaml
---
name: your-skill-name
description: What it does. Use when [trigger phrases]. Handles [file types / capabilities].
---
```

- **name** (required): kebab-case only, no spaces/capitals/underscores, should match the folder name. No `claude` or `anthropic` in the name (reserved, and frontmatter enters the system prompt).
- **description** (required): MUST include both what it does AND when to use it (trigger conditions). Under 1024 characters. No XML angle brackets. Include the specific tasks a user might type. Mention file types if relevant.
- **metadata** (optional): author, version, mcp-server, etc.
- **license / compatibility** (optional): for open-sourcing and declaring environment needs.

### Description formula

`[What it does] + [When to use it, with trigger phrases] + [Key capabilities]`

Good:
```
description: Analyzes Figma design files and generates developer handoff docs.
Use when the user uploads .fig files, asks for "design specs", "component
documentation", or "design-to-code handoff".
```

Bad:
```
description: Helps with projects.                # too vague, no triggers
description: Implements the Project entity model. # too technical, no user triggers
```

## Writing the instructions

- **Be specific and actionable.** "Run `python scripts/validate.py --input {file}`; if it fails, common causes are missing required fields or bad date formats" beats "validate the data."
- **Don't state the obvious.** Claude already knows how to code and can read the repo. Only write what changes how Claude thinks: decisions, definitions, gotchas.
- **Include error handling.** Name the common failure and the fix.
- **Avoid railroading.** Provide the information and guardrails, then let Claude adapt.
- **Reference bundled files clearly:** "Before writing queries, consult `references/api-patterns.md` for rate-limit and pagination guidance."

## The Gotchas section

The highest-signal content in any skill. Capture the edge cases and failure points found through real use: the API quirk, the format that breaks the parser, the flag that silently does the wrong thing. A skill with rich gotchas is worth ten with none.

## Kinds of skills (Anthropic's observed categories)

Document/asset creation, workflow automation, MCP enhancement, library/API reference, product verification/testing, data fetching and analysis, code scaffolding, code quality/review, CI/CD and deployment, runbooks, infrastructure ops. Most GTM and knowledge-work skills are the first three.

## Testing (hand off to skill-test for the full run)

1. **Triggering tests.** List phrases that should load it and phrases that should not.
   - Should: "help me set up a new ProjectHub workspace", "initialize a ProjectHub project"
   - Should NOT: "what's the weather", "write me some Python"
2. **Functional tests.** Valid outputs generated, error handling works, edge cases covered.
3. **Performance comparison.** Same task with and without the skill: fewer back-and-forth turns, fewer failed calls, fewer tokens.

## Iteration signals

- **Undertriggering** (doesn't load when it should, users enable it manually): add detail and keywords to the description.
- **Overtriggering** (loads on irrelevant queries): add negative triggers, tighten scope.
- **Inconsistent output:** improve the instructions, add error handling, add a gotcha.

Skills are living documents. Bring real edge cases back into the skill as you hit them.

## Distribution

- **Personal:** `~/.claude/skills/<name>/`.
- **Team:** check into the repo at `.claude/skills/<name>/`, or host on GitHub (public repo, repo-level README for humans, screenshots) and, for scaling teams, an internal plugin marketplace.
- Skills compose: reference another skill by name and Claude invokes it if installed.
