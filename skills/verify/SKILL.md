---
name: verify
description: "Pressure-test code that was just built. Spin up adversarial agents to hunt bugs, check security, and challenge assumptions. Invoke with '/verify', 'verify this', 'pressure test this', 'is this solid', 'review what was built', or 'hunt for bugs'. Use after building a feature or before shipping."
---

# Verify

Run an adversarial review of code that was just built. Agents hunt bugs, the verifier challenges everything.

## Preflight
- If not in a git repo: "Navigate to a project directory first."
- If no recent changes (`git diff --stat` empty and no new files): "Nothing to verify. Build something first."

## Workflow

**Step 1: Scope what to verify** — Run `git diff main...HEAD --stat` or `git diff --stat` to see what changed. Read the changed files to understand what was built. Before dispatching reviewers, state the explicit success criteria in one line (e.g., "must handle empty input, must not leak secrets in logs, must return 200 on happy path"). Weak criteria ("make sure it works") produce weak reviews — name what "solid" means for this change.

**Step 2: Spin up reviewers in parallel** — Launch 3 agents simultaneously, each with a different lens. Use `general-purpose` subagents:
- **Bug hunter** — "Read these files. Find bugs, logic errors, missing edge cases, and things that would break in production. Run the code if possible."
- **Security reviewer** — "Read these files. Find security issues: injection, auth bypasses, exposed secrets, unsafe inputs, OWASP top 10."
- **Adversarial verifier** — "Read these files. Challenge every assumption. What happens with empty input? Null? Huge payloads? Concurrent access? What would a malicious user do?"

**Step 3: Synthesize findings** — Collect results from all three agents. Deduplicate. Rank by severity (critical / warning / nit). Present as a single report.

**Step 4: Offer to fix** — For each critical/warning finding, offer to fix it. Don't auto-fix without confirmation.

## Gotchas
- Agents can't see each other's findings — dedup in Step 3 or you'll report the same issue 3x
- If the diff touches multiple services, scope each reviewer to one service — cross-service findings come from synthesis, not individual agents
- `git diff main...HEAD` misses uncommitted new files — also run `git status` to catch them
- Agents sometimes flag TODOs and commented-out code as "bugs" — filter these in synthesis
- Large diffs (>500 lines) cause agents to skim — split into file groups and assign to separate agents

## Rules
- Run reviewers in parallel for speed
- Use sonnet-model agents for reviewers, opus for the adversarial verifier
- Never auto-fix — present findings and let the user decide
- If everything looks clean, say so. Don't invent issues to justify the review.
