---
title: "Terminal Basics"
description: How to start Claude Code, read the interface, and navigate your first session.
sidebar:
  order: 2
---

## Starting a Session

Navigate to your project root, then launch:

```bash
cd my-project
claude
```

You'll see the Claude Code REPL — a prompt where you type instructions in plain English.

## The Interface

```
claude >  ← your prompt here
```

Claude responds with:
- **Text** — explanations, answers, plans
- **Tool calls** — file reads, edits, bash commands (shown inline)
- **Confirmation prompts** — for risky actions (file writes, commands)

## Permission Modes

Claude Code has three permission levels:

| Mode | What it means |
|---|---|
| Default | Asks before writing files or running commands |
| `--dangerously-skip-permissions` | Skips all confirmation prompts (use carefully) |
| `/allowed-tools` | Fine-grained control per tool type |

For day-to-day use, default mode is safest. You'll see prompts like:

```
Claude wants to write to src/utils/helper.ts — Allow? [y/n/always]
```

## Useful Startup Flags

```bash
claude                        # interactive REPL
claude "fix the failing test" # one-shot command, non-interactive
claude --model claude-opus-4-7 # use a specific model
claude --continue             # resume the last conversation
claude --resume <session-id>  # resume a specific past session
```

## Key Keyboard Shortcuts

| Shortcut | Action |
|---|---|
| `Ctrl+C` | Cancel current operation |
| `Ctrl+D` | Exit Claude Code |
| `↑` / `↓` | Navigate prompt history |
| `/` | Trigger a slash command |

## Slash Commands

Type `/` to see all available commands. Most useful ones:

| Command | What it does |
|---|---|
| `/help` | Show all commands |
| `/clear` | Clear conversation context |
| `/compact` | Summarise context to save tokens |
| `/config` | Open settings |
| `/cost` | Show token usage for this session |

## Checking Your Setup

```bash
# Verify installation
claude --version

# Check which model is active
claude /config
```

## Next: Writing Effective Prompts

The quality of Claude Code's output depends heavily on how you phrase your requests. See [Prompting Guide →](/public/claude-code/03-prompting-guide/)
