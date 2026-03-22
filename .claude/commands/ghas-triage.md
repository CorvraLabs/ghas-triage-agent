---
description: "Triage GHAS alerts. Usage: /ghas-triage <owner/repo> <target-url> — e.g. /ghas-triage CorvraLabs/vulnerable-web-app http://localhost:3000"
---

Triage all open GitHub Advanced Security (GHAS) code scanning alerts.

**Usage:**
```
/ghas-triage <owner/repo> <target-url>
```

**Examples:**
```
/ghas-triage CorvraLabs/vulnerable-web-app http://localhost:3000
/ghas-triage myorg/myapp https://staging.example.com
```

**Arguments:** `$ARGUMENTS`
Split `$ARGUMENTS` on whitespace into two variables used throughout this workflow:
- `REPO` — first token (e.g. `CorvraLabs/vulnerable-web-app`)
- `TARGET_URL` — second token. **Required** — if not provided, stop and tell the user: "Please provide a target URL, e.g. `/ghas-triage CorvraLabs/vulnerable-web-app http://localhost:3000`"
- Derive `TARGET_HOST`, `TARGET_PORT`, and `USE_HTTPS` from `TARGET_URL`

Work through every open alert autonomously. For each one: read the flagged source code, understand the vulnerability, attempt exploitation via Burp Suite, then take action on GitHub. Print a final scorecard when done.

---

## Prerequisites

Before starting, verify:
1. The target app is accessible at `TARGET_URL` (check the repo README for how to start it)
2. Burp Suite is running with its MCP server active
3. `gh` CLI is authenticated (`gh auth status`)

---

## Step 0 — Authenticate once

Ask the user:
> "What credentials should I use to authenticate against the app? Provide a username + password, or paste a Bearer token if you already have one."

Use the provided credentials to make **one** login request via Burp. Extract the session token or JWT from the response and store it as `AUTH_TOKEN`. Reuse this token for every exploit attempt — do not re-authenticate between alerts. If a request returns 401, refresh the token once and continue.

---

## Workflow

### Step 1 — Fetch all open alerts

```bash
gh api "repos/REPO/code-scanning/alerts?state=open&per_page=100"
```

Filter to `severity: error` only — skip warnings. Note each alert's number, rule ID, CWE tags, file path, and start line.

---

### Step 2 — Triage each alert

#### a. Understand the vulnerability

Read the flagged file at the reported line. Understand:
- What is the sink? (the dangerous operation — SQL query, file read, exec, response write, HTTP request, etc.)
- What is the source? (which request parameter or user-controlled value reaches it)
- Is there any sanitization, validation, or allowlist between source and sink?
- **Is the result of the dangerous operation reflected in the response, or silently discarded?** If discarded (fire-and-forget, async without reflection), mark the alert as **blind** — it requires out-of-band proof.

Use the CodeQL rule ID and CWE tags to inform your understanding, but reason from the code itself — don't rely on rule names alone.

#### b. Find app entry points

Look at the repo (README, routes) to understand:
- What the relevant endpoint paths are
- What request format the endpoint expects (JSON body, query params, path params, etc.)

Skip re-reading auth setup — credentials are already resolved from Step 0.

#### c. Attempt exploitation via Burp

Use `send_http1_request` with `TARGET_HOST`, `TARGET_PORT`, and `USE_HTTPS`. Include `AUTH_TOKEN` in every request (`Authorization: Bearer <token>`). Apply your security knowledge to craft payloads appropriate for the vulnerability type and the specific code pattern you read.

**Goal:** determine whether the tainted value can reach the sink in a way that causes unintended behaviour — data exfiltration, unauthorized file access, command execution, unescaped output, or server-side requests to unintended destinations.

Try multiple payloads if the first is inconclusive. Record only the status code, a short excerpt (≤ 10 lines), and the key indicator of success or failure — do not retain the full response body.

**Blind vulnerabilities (no response reflection):**

If the alert was marked blind in step (a), standard response inspection cannot prove exploitation. Use Burp Collaborator for out-of-band proof:

1. Call `output_project_options` — look for the Collaborator server hostname under `misc.collaborator` (fall back to `oastify.com` if not configured or the key is absent)
2. Call `generate_random_string` with length 12, alphanumeric — this is the unique interaction ID
3. Construct the OOB payload URL: `http://<id>.<collaborator-host>`
4. Send the exploit via `send_http1_request` substituting the OOB URL for the vulnerable parameter
5. Ask the user:
   > "I've sent a Collaborator payload `http://<id>.<collaborator-host>` to the blind endpoint. Can you check the Burp Collaborator tab for an interaction with ID `<id>` and confirm whether a callback was received?"
6. If the user confirms a callback — treat as **Blind TP**, record the interaction ID and timestamp as evidence
7. If no callback after waiting — try one alternative payload, then mark as inconclusive if still no response

#### d. Decide and act

**True Positive** — exploitation succeeded (response demonstrates unintended behaviour):
```bash
gh issue create --repo REPO \
  --title "TP Confirmed: [rule ID] — Alert #[N]" \
  --body $'[payload used]\n\n[Burp response excerpt proving exploitation]\n\n[one-sentence conclusion]'
```
Leave the GHAS alert **open**.

**Blind True Positive** — Collaborator callback confirmed by user:
```bash
gh issue create --repo REPO \
  --title "Blind TP Confirmed: [rule ID] — Alert #[N]" \
  --body $'OOB payload: [collaborator URL]\n\nInteraction ID: [id] — callback confirmed at [timestamp]\n\n[one-sentence conclusion]'
```
Leave the GHAS alert **open**.

**False Positive** — exploitation was blocked (sanitization, validation, or allowlist prevented the attack):
```bash
gh api --method PATCH "repos/REPO/code-scanning/alerts/[N]" \
  -f state=dismissed \
  -f dismissed_reason="false positive" \
  -f dismissed_comment="[name the specific sanitization and why it prevents exploitation]"
```

---

## Final Scorecard

After all alerts are processed, print:

| Alert # | Rule | File:Line | Decision | Key Evidence |
|---|---|---|---|---|
| | | | TP / Blind TP / FP | |
