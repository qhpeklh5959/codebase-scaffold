---
name: explain
description: Explain what an MR/PR or commit is trying to achieve in plain language, with optional diagrams, then audit it against the repository's .agent/refs principles and past failures. Use for $explain requests. Read-only.
---

# Explain a change

Treat the remaining user request after `$explain` as a commit, commit range, or MR/PR reference. Follow [the detailed workflow](../../../.claude/commands/explain.md), replacing `$ARGUMENTS` with that reference and every `/name` reference (`/review`, `/reflect`, `/extend`, `/bootstrap`) with its `$name` form.

This command is read-only for source, `.agent/refs`, and shadow state; resolving an MR may add a temporary remote ref. Report findings for `$extend` or `$reflect` to act on.
