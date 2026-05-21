---
title: "Claude Code: Introduction"
description: What Claude Code is, how it differs from the web UI, and why it changes how engineers work.
sidebar:
  order: 1
---

## What is Claude Code?

Claude Code is Anthropic's official **command-line interface (CLI)** for Claude — a terminal-based AI coding assistant that runs directly in your development environment.

Unlike the web UI at claude.ai, Claude Code:

- Runs inside your terminal alongside your actual project files
- Can read, write, and execute code in your local environment
- Maintains context across your entire codebase — not just what you paste
- Integrates with VS Code, JetBrains, and other IDEs as a sidebar extension

## Claude Code vs Claude Web

| Feature | Claude Web (claude.ai) | Claude Code (CLI) |
|---|---|---|
| Access | Browser | Terminal / IDE |
| File access | Manual paste only | Full local filesystem |
| Context | Conversation window | Entire codebase |
| Code execution | No | Yes (with permission) |
| Git integration | No | Yes |
| Best for | Chat, drafting, Q&A | Engineering tasks |

## Why It Matters

The fundamental shift: you stop copy-pasting code into a chat window and start having a conversation *inside your project*.

Claude Code can:
- Read any file in your project before answering
- Write changes directly to files
- Run tests and commands
- Propose and execute multi-step tasks

> "The difference between Claude Web and Claude Code is like the difference between calling a contractor on the phone vs having them walk through your house."

## Installation

```bash
npm install -g @anthropic-ai/claude-code
```

Requires Node.js 18+ and an Anthropic API key (or Claude Pro/Max subscription).

After install, launch from any project directory:

```bash
claude
```

## Next Steps

- [Terminal Basics →](/public/claude-code/02-terminal-basics/)
- [Prompting Guide →](/public/claude-code/03-prompting-guide/)
- [Workflow Reference →](/public/claude-code/04-workflow-reference/)
