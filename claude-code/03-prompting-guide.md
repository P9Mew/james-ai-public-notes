---
title: "Prompting Guide"
description: How to write prompts that get precise, useful results from Claude Code.
sidebar:
  order: 3
---

## The Core Principle

Claude Code has full context of your project. A good prompt tells Claude:

1. **What** you want done
2. **Where** (which file, function, test)
3. **Why** (constraint, goal, or expected behaviour)

You don't need to paste code — just refer to it by name.

## Prompt Patterns That Work

### Be specific about the target

```
# Vague — Claude has to guess
"Fix the bug in the auth module"

# Precise — Claude knows exactly where to look
"Fix the JWT expiry check in src/auth/token.ts:validateToken() —
it's not handling the case where exp is undefined"
```

### State the outcome, not the method

```
# Prescriptive — constrains Claude unnecessarily
"Add a try/catch block around the fetch call in api.ts"

# Outcome-focused — gives Claude room to choose the right approach
"Make the fetch call in api.ts resilient to network failures —
it currently crashes the process if the API is unreachable"
```

### Give context when it matters

```
"Refactor the UserService class to use dependency injection.
We're migrating to a testing setup that requires injectable mocks —
don't change the public interface, only the internal wiring."
```

### Use constraints to control scope

```
"Add pagination to the /posts endpoint.
- Keep the response shape identical, just add page and per_page query params
- Don't touch the database layer — pagination at the SQL level is a separate ticket
- Add a test for the default page size"
```

## Prompts for Common Tasks

### Explaining code
```
"Explain what the processQueue() function in worker.ts does,
focusing on the retry logic — I'm trying to understand when it gives up."
```

### Writing tests
```
"Write unit tests for the PricingEngine class in src/pricing/.
Cover the edge cases for zero quantities and negative discounts.
Use the existing test patterns in __tests__/cart.test.ts."
```

### Debugging
```
"This test is failing: [paste error].
Read the relevant source files and tell me what's wrong before touching anything."
```

### Refactoring
```
"The three functions in utils/transform.ts all do very similar things.
Consolidate them into one with options. Don't change any callers yet —
just show me what the unified function would look like."
```

## What NOT to Do

| Avoid | Why |
|---|---|
| Pasting large code blocks | Claude already has the file — just name it |
| Vague requests like "improve this" | Claude needs a direction |
| Asking for everything at once | Break into sequential steps |
| Skipping the "why" | Context prevents wrong-direction fixes |

## Working Iteratively

Claude Code sessions work best as dialogue:

```
You: "Read the UserController and tell me what it's doing before we change anything."
Claude: [reads and summarises]
You: "Good. Now extract the validation logic into a separate Validator class."
Claude: [makes the change]
You: "Run the tests and fix any failures."
```

Each step builds on the previous one. You're the architect; Claude is the hands.

## Next: Full Workflow Reference

See [Workflow Reference →](/public/claude-code/04-workflow-reference/) for the end-to-end engineering workflow.
