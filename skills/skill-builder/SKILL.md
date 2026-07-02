---
name: skill-builder
description: "Build a new Claude skill from a plain-language description. Use when the user says 'build a skill', 'create a skill', 'make a skill for', 'turn this into a skill', 'I keep doing X, let's skill it', or wants to package a repeated workflow. Produces a correctly-named skill folder with a triggering SKILL.md (frontmatter plus instructions), optional references/ and scripts/, and a trigger test. Not for auditing or slimming an existing skill (use refactor-skill) or running trigger/output tests (use skill-test)."
metadata:
  author: Justin Holmes
  version: 1.0
---

# Skill Builder

Turn a repeated workflow into a skill. A skill is a folder Claude loads on demand: `SKILL.md` (required) plus optional `references/`, `scripts/`, `assets/`. The payoff is progressive disclosure, only the frontmatter description sits in context until the skill is actually needed. Full spec and examples in [reference.md](reference.md).

## Preflight

- Confirm the workflow has been run at least three times. If it's brand new, say so and push back: skills lock in steps you haven't validated yet. Do it by hand first, skill it on the fourth run.
- Ask for the 2-3 concrete use cases the skill should cover and what a good output looks like, if the user hasn't said.

## Steps

1. **Name it.** kebab-case, matches the folder name, no `claude` or `anthropic` in the name (reserved). Create `~/.claude/skills/<name>/` for a personal skill, or `.claude/skills/<name>/` inside a project repo to check it in for a team.

2. **Write the description first, it is the trigger.** Formula: `[what it does] + [when to use it, with the exact phrases a user would say] + [key capabilities or file types]`. Under 1024 characters, no angle brackets. This one field decides whether the skill ever fires, so spend real effort here. See the good and bad examples in [reference.md](reference.md).

3. **Draft SKILL.md from the template.** Copy [template.md](template.md). Keep the body to the router: numbered steps, specific and actionable ("Run `python scripts/x.py --input file`", not "process the data"). Delete anything Claude already does by default. Target under 30 lines and push detail into `references/`.

4. **Add a Gotchas section.** This is the highest-signal content in any skill: the edge cases and failure modes learned the hard way. Thin gotchas means a thin skill.

5. **Move heavy content out.** Long tables, API signatures, examples, and templates go in `references/*.md`, linked from SKILL.md as `[name](references/name.md)`. Runnable code goes in `scripts/`.

6. **Write a trigger test.** List three phrases that SHOULD load the skill and three that should NOT. Confirm the description covers the should-fire cases, then hand to `skill-test` for a full run.

## Gotchas

- The file must be named exactly `SKILL.md`, case-sensitive. No variations, no `README.md` inside a skill folder (docs live in SKILL.md or references/). A repo distributing the skill can still have a repo-level README for humans.
- Vague descriptions are the number-one failure. "Helps with projects" never triggers. Name the trigger phrases a real user would type.
- Don't railroad: give steps and guardrails, not a rigid script that stops Claude adapting to context.
- Undertriggering (skill doesn't load when it should): add trigger keywords, especially technical terms, to the description. Overtriggering (loads on irrelevant queries): add negative triggers and tighten scope.
- A 200-line SKILL.md is a manifesto, not a skill. One job per skill. If it needs three pages to explain itself, it's three skills.
- Iterate on a single hard task until Claude nails it, then extract the winning approach into the skill. Broader testing comes after you have a working foundation.
