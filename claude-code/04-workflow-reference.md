---
title: "Workflow Reference"
description: End-to-end engineering workflow with Claude Code — from feature request to merged PR.
sidebar:
  order: 4
---

## The Standard Loop

```
Understand → Plan → Implement → Test → Review → Commit
```

Claude Code has skills (slash commands) for each phase. The key principle: **don't skip phases**. Each step prevents errors in the next.

## Phase 1: Understand

Before writing a single line, make Claude read the relevant code:

```
"Read src/payments/ and tell me how the checkout flow works.
I need to understand it before adding a new payment method."
```

This builds shared context. Claude's answers in later steps will be accurate because it actually read the code, not guessed.

## Phase 2: Plan

For any non-trivial change, generate a plan first:

```
"Now that you understand the payment flow, plan how to add Apple Pay.
List the files that need to change and what changes each requires.
Don't write any code yet."
```

Review the plan. Redirect if needed. Only then proceed to implementation.

## Phase 3: Implement

With a confirmed plan:

```
"Implement step 1 from the plan — the PaymentMethod interface changes.
Follow the existing patterns in src/payments/stripe.ts."
```

Break implementation into steps. Commit after each step passes tests.

## Phase 4: Test

```
"Run the existing payment tests. If any fail, read the error carefully
and explain what's wrong before attempting a fix."
```

Never fix failures blindly. Read first, diagnose, then fix.

## Phase 5: Review

Before committing:

```
"Review the changes we've made. Check for:
- Any edge cases we haven't handled
- Inconsistencies with the existing codebase style
- Missing error handling
List issues found; don't fix yet."
```

## Phase 6: Commit

```
"Stage the changed files and create a commit. Message should explain
WHY we made this change (adding Apple Pay support for checkout), not just what."
```

## Command Cheatsheet

```bash
# Start session
claude

# One-shot (non-interactive, good for CI or scripts)
claude "run the tests and report failures"

# Resume last session (keeps context)
claude --continue

# Specific model
claude --model claude-opus-4-7

# Compact context (when sessions get long)
# Inside session:
/compact

# See token usage
/cost

# Clear and start fresh
/clear
```

## Multi-File Patterns

Claude Code handles multi-file changes well. Be explicit:

```
"This change touches three files: the model, the controller, and the test.
Do them in that order. Confirm after each file before moving to the next."
```

## Working with Git

```
"Show me the diff of what we've changed so far."
"Stage only the files in src/payments/ — leave the config changes unstaged."
"Create a commit with a conventional commit message (feat: add Apple Pay)."
```

## Memory: CLAUDE.md

Put persistent instructions in `CLAUDE.md` at your project root. Claude Code reads it at the start of every session:

```markdown
# CLAUDE.md
## Conventions
- Tests use Vitest, not Jest
- All async functions must have explicit error handling
- Never modify the public API without updating the OpenAPI spec

## Architecture
- src/domain/ — business logic (no framework imports)
- src/infra/  — database, HTTP, external services
```

This eliminates the need to repeat context every session.

## Parallel Work with Worktrees

For large features, use `git worktree` so Claude can work on multiple branches simultaneously without switching:

```bash
git worktree add ../feature-payments feature/payments
cd ../feature-payments
claude  # works here without affecting main working tree
```

See [Using Git Worktrees](/public/claude-code/using-git-worktrees/) for full guide.
