# claude-code-codex-skill

> **Delegate coding tasks to OpenAI Codex right inside Claude Code** — let Claude think, let Codex build.

Claude Code is brilliant at architecture, reasoning, and ambiguous problems. OpenAI Codex is a fast, cost-effective autonomous coder. This skill wires them together: Claude designs, Codex executes. You get two specialized AIs collaborating on every task.

## The idea in one line

```
Claude (strategy) → Codex (execution) → back to Claude (review)
```

## What it does

- Invokes **Codex CLI** (`codex exec`) as an autonomous agent with full workspace access
- Supports **multi-turn sessions** — continue a conversation with `--session <id>`
- Captures every shell command, file write, and agent message into a clean markdown report
- Streams live progress to stderr so you see what Codex is doing in real time
- Works seamlessly on **Windows (Git Bash), Linux, and macOS**

## Why use Codex from inside Claude Code?

| Scenario | Why it works |
|---|---|
| Batch refactoring across many files | Codex autonomously reads, edits, and verifies |
| Writing tests for existing code | Point it at the source — it figures out the rest |
| Repetitive code generation | Fast and cheap at pattern-following tasks |
| Multi-file coordinated changes | Full workspace access, no copy-pasting |
| Second coder review | Ask Codex to critique Claude's plan |

Claude handles the **why** and the **what**. Codex handles the **how**.

## Prerequisites

1. [Node.js](https://nodejs.org/) 18+
2. OpenAI Codex CLI: `npm install -g @openai/codex`
3. OpenAI API key configured for the Codex CLI

## Installation

**1. Clone into your Claude skills directory:**

```bash
git clone https://github.com/AshlynYang-dev/claude-code-codex-skill \
  ~/.claude/skills/codex
```

**2. Register the skill in Claude Code:**

Add to your `~/.claude/settings.json` (or project-level `.claude/settings.json`):

```json
{
  "skills": [
    "~/.claude/skills/codex"
  ]
}
```

Restart Claude Code — you'll see **codex** listed as an available skill.

## Usage

Claude Code invokes this skill automatically when the task calls for coding execution. You can also trigger it explicitly:

```
/codex Add input validation and error handling to the login form
```

Or call the script directly:

```bash
# New task
~/.claude/skills/codex/scripts/ask_codex.sh \
  "Add retry logic with exponential backoff to the API client" \
  --file src/api/client.ts

# Continue a session
~/.claude/skills/codex/scripts/ask_codex.sh \
  "Now add unit tests for the retry logic" \
  --session <session_id_from_previous_run>

# Read-only analysis (no file changes)
~/.claude/skills/codex/scripts/ask_codex.sh \
  "Review this code and identify potential race conditions" \
  --file src/queue.ts \
  --read-only

# Specify a different workspace
~/.claude/skills/codex/scripts/ask_codex.sh \
  "Refactor the auth module" \
  --workspace /path/to/other/project
```

## Options

| Flag | Description |
|---|---|
| `--file <path>` | Priority entry-point file (repeatable; Codex will explore from here) |
| `--session <id>` | Resume a previous conversation thread |
| `--workspace <path>` | Target directory (default: current directory) |
| `--model <name>` | Override Codex model |
| `--reasoning <level>` | `low` / `medium` (default) / `high` |
| `--read-only` | Analysis only — no file changes |

## Output

On success the script prints:

```
session_id=<thread_id>     ← save this for follow-up calls
output_path=<file.md>      ← full report: commands run, files changed, agent messages
```

Claude Code reads `output_path` and incorporates the result into the conversation.

## How multi-turn works

```bash
# Turn 1
result=$(~/.claude/skills/codex/scripts/ask_codex.sh "Build a REST API for users")
session=$(echo "$result" | grep session_id= | cut -d= -f2)

# Turn 2 — Codex remembers everything from Turn 1
~/.claude/skills/codex/scripts/ask_codex.sh \
  "Add JWT authentication to the endpoints you just created" \
  --session "$session"
```

## File structure

```
codex/
├── SKILL.md            # Claude Code skill definition (auto-loaded)
├── .gitignore          # Keeps .runtime/ outputs private
└── scripts/
    └── ask_codex.sh    # The callable script
```

## License

MIT
