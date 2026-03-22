# GHAS Triage Agent

A Claude Code skill that autonomously triages GitHub Advanced Security (GHAS) code scanning alerts by reading source code and attempting live exploitation via Burp Suite Then takes action directly on GitHub.

## How it works

For each open GHAS alert the skill will:

1. **Read** the flagged file and line to understand the vulnerable code pattern
2. **Authenticate** to the running app and send crafted exploit payloads via Burp Suite
3. **Decide** — true positive (exploitation succeeded) or false positive (blocked by sanitization)
4. **Act** — creates a GitHub issue with proof-of-exploitation for TPs, or dismisses the alert with a detailed explanation for FPs
5. **Score** — prints a final triage table when all alerts are processed

No pre-built rules or lookup tables. The agent reasons about the code and exploit results itself.

## Prerequisites

| Requirement | Notes |
|---|---|
| [Claude Code](https://claude.ai/code) | The skill runs as a `/ghas-triage` slash command |
| [Burp Suite](https://portswigger.net/burp) | Must be running with the [Burp MCP extension](https://github.com/PortSwigger/mcp-server) active |
| [gh CLI](https://cli.github.com) | Must be authenticated (`gh auth login`) with `repo` scope |

## Installation

```bash
git clone https://github.com/CorvraLabs/ghas-triage
cd ghas-triage
```

Open the `ghas-triage` directory in Claude Code. The `/ghas-triage` command is available immediately — no install step needed.

### Make it available globally

To use `/ghas-triage` from any project in Claude Code, copy the skill to your global commands directory:

```bash
cp .claude/commands/ghas-triage.md ~/.claude/commands/ghas-triage.md
```

Skills in `~/.claude/commands/` are available in every Claude Code session regardless of the working directory.

## Usage

```
/ghas-triage owner/repo target-url
```

**Examples:**
```
/ghas-triage CorvraLabs/vulnerable-web-app http://localhost:3000
/ghas-triage myorg/myapp https://staging.example.com
```

The agent will work through every open code scanning alert in the repo, attempt exploitation against the target app, and update GitHub accordingly.


## GitHub actions taken

| Outcome | Action |
|---|---|
| True Positive | Creates a GitHub issue with payload, Burp response excerpt, and conclusion. Alert left open. |
| False Positive | Dismisses the GHAS alert with `dismissed_reason: false positive` and a comment naming the exact sanitization. |

## Demo target

This skill was built and validated against [NoteKeeper](https://github.com/CorvraLabs/vulnerable-web-app) — a deliberately vulnerable Node.js app with 4 true positives and 4 false positives.
