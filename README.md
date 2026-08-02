# dodo

Two-tier AI coding agent. Claude Code designs, free models execute.

## Install

```bash
# 1. Install OpenCode
npm install -g opencode-ai

# 2. Install dodo globally
# Copy the dodo script to your npm global bin:
cp dodo "$(npm config get prefix)/bin/dodo"

# Windows: also create the wrappers
# Copy dodo.cmd and dodo.ps1 to the same directory
```

## Usage

```bash
# Interactive session (like claude)
dodo

# One-shot
dodo "add a login endpoint to server.js"

# Force free model
dodo --exec "create a hello world script"

# Force Claude (paid)
dodo --design "design an auth architecture"

# Stats
dodo --stats
```

## How routing works

```
You type a task
       |
   Classifier (zero cost, keyword-based)
       |
   +---+---+--------+
   |       |        |
 simple  complex  design
   |       |        |
 FREE    FREE     Claude
 model   model    (paid)
         breaks
         into
         subtasks
         routes
         each one
```

| Tier | Model | Cost | When |
|------|-------|------|------|
| EXECUTE | deepseek-v4-flash-free | FREE | simple coding tasks |
| EXECUTE-HARD | nemotron-3-ultra-free | FREE | complex tasks (divide & conquer) |
| DESIGN | Claude Opus | paid | architecture, planning, review |

## Interactive commands

| Command | What it does |
|---------|-------------|
| `/stats` | Usage statistics |
| `/session` | Current session info |
| `/memory` | View stored facts |
| `/remember X` | Store a fact |
| `/design X` | Force Claude |
| `/exec X` | Force free model |
| `/help` | Help |

## Config

```bash
# Use a different free model
export DODO_FREE_MODEL="opencode/mimo-v2.5-free"

# Use a different strong free model for complex tasks
export DODO_HARD_MODEL="opencode/nemotron-3-ultra-free"
```

Available free models (no API key needed):
- `opencode/deepseek-v4-flash-free` (default)
- `opencode/nemotron-3-ultra-free` (complex tasks)
- `opencode/mimo-v2.5-free`
- `opencode/ling-3.0-flash-free`
- `opencode/laguna-s-2.1-free`

## Requirements

- Node.js 18+
- [OpenCode](https://github.com/anomalyco/opencode) (`npm i -g opencode-ai`)
- [Claude Code](https://claude.ai/code) (only needed if you want the design tier)
