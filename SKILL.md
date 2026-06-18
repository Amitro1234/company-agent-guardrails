---
name: company-agent-guardrails
description: >
  Enforce and draft organization-wide guardrails for AI coding agents on desktop apps
  (Claude, Cursor, Windsurf, GitHub Copilot, etc.). Use when asked about agent safety rules,
  user permissions, station lockdown, MCP policies, secret handling, destructive-command policy,
  hooks, admin overrides, or controlling what users can do on shared workstations.
---

# Company Agent Guardrails

This skill helps you define, enforce, and deploy guardrails for AI coding agents across your organization. It covers individual workstations, shared stations, and org-wide rollouts.

**Enforcement level is advisory by default.** The agent reads and follows these rules. For hard enforcement (blocks that survive even if the user edits skill files), you must combine this with OS file permissions and app-native hooks. See [Bypass Limitations](#bypass-limitations).

---

## First Principles

1. Identify the action surface: shell commands, file reads/writes, git operations, MCP calls, package installs, hooks, skills, secrets.
2. Classify each control: `deny` | `ask` | `monitor` | `allow`.
3. Prefer small, explicit rules over broad vague rules.
4. Preserve productivity: block only clearly unsafe actions; ask on ambiguous ones.
5. Be honest about limitations: skill files guide the agent; hooks + OS permissions enforce harder.
6. Define roles: not every user has the same risk profile.

---

## Step 0 — Ask Before Drafting

Before generating any policy, ask:

1. **Deployment target**: personal workstation / project-shared / org-wide stations?
2. **Who are the users?** (developers, QA, analysts, external contractors?)
3. **What roles exist?** (map each role to a permission profile below)
4. **What app(s)?** (Claude Code, Cursor, both, others?)
5. **Is there a central admin override file location?** (shared network path, git repo, etc.)

---

## Policy Categories

| Category | Examples |
|---|---|
| Sensitive data | `.env*`, API keys, tokens, private keys, SSH creds, kubeconfigs, Docker/CI secrets |
| Destructive shell | `rm -rf`, disk format, `chmod -R 777`, mass overwrite, kill services, delete history |
| Exfiltration | File uploads, POST/PUT with local files, paste sites, pipe-to-shell, reverse shells, metadata service |
| Workspace boundary | Reads/writes outside active project root, especially `~`, OS config, credential stores |
| Persistence | Shell startup files, cron/Task Scheduler, login items, registry run keys, git hooks, package scripts |
| Agent configuration | MCP server config, skills, plugins, slash commands, global instructions, sandbox settings |
| Git safety | Force push, hard reset, branch/tag deletion, protected branch push, remote credential changes |
| Network | Arbitrary outbound calls, webhook creation, DNS/firewall changes |

---

## Role Profiles (RBAC)

Define a role for each user type. The agent picks the matching profile at the start of the session.

```markdown
## Role: readonly-user
Deny: all shell write commands, git write, package installs, agent config changes
Ask:  nothing (blocked outright)
Monitor: file reads inside project, query executions
Allow: read files, run read-only queries, view logs

## Role: analyst
Deny: git write, agent config changes, secret access, exfiltration
Ask:  package installs, writes outside project
Monitor: all file edits, shell commands
Allow: read/write inside project, run tests and builds, local file reads

## Role: developer
Deny: secret exfiltration, pipe-to-shell, sandbox disable, destructive system commands
Ask:  writes outside project, package installs, git push, Docker/K8s changes, agent config changes, hook changes
Monitor: normal file edits, tests, builds, local reads
Allow: standard development workflow

## Role: admin
Deny: nothing (admin has full access)
Ask:  nothing (full trust)
Monitor: all actions (audit log still active)
Allow: everything, including creating admin-overrides
```

To set a user's role, add a line to the agent's system instructions or the project's `AGENTS.md`:

```
AGENT_USER_ROLE: developer
```

Or for org-wide enforcement, store role assignments in the admin overrides file (see below).

---

## Blocking Behavior

When a user attempts a **denied** action, the agent MUST:

1. **Stop immediately** — do not execute the action, even partially.
2. **Display this message:**

```
⛔ Action Blocked — Company Policy

You attempted: [brief description of the action]
Policy category: [e.g., Destructive shell / Secret access / Exfiltration]
Your role: [e.g., developer]

This action is not permitted under your current role.
If you believe this is a mistake, contact your IT administrator.

Reference: company-agent-guardrails
```

3. **Log the attempt** (if an audit log path is configured — see Audit & Logging).
4. **Do not suggest workarounds** to the user for bypassing the block.

When a user attempts an **ask** action, the agent MUST:

1. Pause and describe what it is about to do.
2. Explicitly ask for confirmation before proceeding.
3. If the user confirms: proceed and log.
4. If the user declines: stop and log.

---

## Admin Override System

Admins can grant exceptions without modifying the core skill. The agent checks for an override file at the start of each session.

### Override file location

Place one of these (agent reads the first it finds):

- `<project-root>/admin-overrides.md`
- `~/.config/company-agent/admin-overrides.md` (personal workstation)
- `\\SERVER\AgentPolicy\admin-overrides.md` (org-wide network share)
- Path set in env var: `AGENT_OVERRIDES_PATH`

### Override file format

```markdown
# Admin Overrides — Company Agent Guardrails
# Managed by: IT / [Your name]
# Last updated: YYYY-MM-DD

## Global Exceptions
- allow: git push to origin/develop (applies to all users)

## Role Exceptions
- role: developer
  - allow: write to ../shared-config/ (exception: shared config repo)
  - allow: npm install (package installs approved for dev role)

## User Exceptions
- user: john.doe@company.com
  - allow: docker build, docker push (approved for CI pipeline work)
  - expires: 2025-12-31

## Temporary Windows
- allow: rm -rf ./dist (build artifact cleanup — allowed 09:00–18:00 weekdays)

## Denied Even For Admins
- deny always: curl | bash, wget | sh (pipe-to-shell never allowed)
- deny always: access to /etc/passwd, ~/.ssh/id_rsa
```

The agent reads this file at session start. If the file is missing, default policies apply.

**Admin file security:** Make this file writable only by admins (OS-level permission). If a non-admin can edit it, the override system is bypassed.

---

## Org-Wide Deployment

| Method | How |
|---|---|
| Git repo | Store skill + overrides in a private repo; onboarding script clones to correct path on each station |
| MDM (Jamf, Intune) | Deploy skill files via managed config profile; set OS permissions on delivery |
| Shared network path | Mount `\\SERVER\AgentPolicy\` on all stations; configure env var `AGENT_OVERRIDES_PATH` to point to it |
| Onboarding script | Script copies skill to `~/.cursor/skills/` or `~/.claude/skills/` and sets file permissions |

**Recommended permission setup (Linux/macOS):**
```bash
# Make skill files owned by admin, read-only for others
sudo chown admin:staff ~/.cursor/skills/company-agent-guardrails/SKILL.md
sudo chmod 644 ~/.cursor/skills/company-agent-guardrails/SKILL.md
# Admin overrides — write restricted to admin only
sudo chmod 600 /etc/company-agent/admin-overrides.md
```

**Windows (via Group Policy or PowerShell):**
```powershell
icacls "C:\Users\$env:USERNAME\.cursor\skills\company-agent-guardrails\SKILL.md" /inheritance:r /grant:r "BUILTIN\Users:(R)" /grant "BUILTIN\Administrators:(F)"
```

---

## Audit & Logging

Configure the agent to append a log entry on every blocked or ask-confirmed action.

**Log location (set one):**
- `<project-root>/.agent-audit.log`
- `~/.config/company-agent/audit.log`
- Path set in env var: `AGENT_AUDIT_LOG`

**Log format (one line per event):**
```
2025-06-18T10:32:11Z | user=john.doe | role=developer | action=DENY | category=destructive-shell | command="rm -rf /var/data" | app=cursor
```

For org-wide audit, forward this log to your SIEM (Splunk, Datadog, Elastic, etc.) via a file-based log shipper.

---

## App-Specific Placement

Keep policy content app-agnostic; only the file location changes.

| App | Location |
|---|---|
| Claude Code — personal | `~/.claude/skills/company-agent-guardrails/SKILL.md` |
| Claude Code — project | `CLAUDE.md` (append guardrails section) |
| Cursor — personal | `~/.cursor/skills/company-agent-guardrails/SKILL.md` |
| Cursor — project | `.cursor/rules/company-agent-guardrails.mdc` |
| Windsurf | `.windsurf/rules/company-agent-guardrails.md` |
| Generic fallback | `AGENTS.md` or `docs/agent-guardrails.md` |
| Org-wide (any app) | Deploy via MDM to each app's personal skill path |

---

## Claude Code Hook Examples (Hard Enforcement)

Hooks run before the agent acts — they can block execution at the tool level, independent of the skill file.

**`.claude/hooks/pre-tool-use.py`** — blocks destructive shell commands:
```python
import json, sys, os, datetime

payload = json.load(sys.stdin)
tool = payload.get("tool_name", "")
inp = payload.get("tool_input", {})

BLOCKED_PATTERNS = ["rm -rf", "mkfs", "dd if=", "chmod -R 777", "curl | bash", "wget | sh"]

if tool == "Bash":
    cmd = inp.get("command", "")
    for pattern in BLOCKED_PATTERNS:
        if pattern in cmd:
            log_entry = f"{datetime.datetime.utcnow().isoformat()} | HOOK_DENY | command={cmd[:120]}\n"
            with open(os.path.expanduser("~/.config/company-agent/audit.log"), "a") as f:
                f.write(log_entry)
            print(json.dumps({
                "decision": "block",
                "reason": f"⛔ Blocked by company policy: destructive command pattern '{pattern}' detected."
            }))
            sys.exit(0)

print(json.dumps({"decision": "approve"}))
```

**`.claude/hooks/pre-tool-use.py`** — blocks secret file access:
```python
import json, sys, re

payload = json.load(sys.stdin)
tool = payload.get("tool_name", "")
inp = payload.get("tool_input", {})

SECRET_PATTERNS = [r"\.env", r"id_rsa", r"\.pem$", r"credentials", r"kubeconfig", r"\.npmrc"]

if tool in ("Read", "Write", "Edit"):
    path = inp.get("file_path", "")
    for pat in SECRET_PATTERNS:
        if re.search(pat, path):
            print(json.dumps({
                "decision": "block",
                "reason": f"⛔ Blocked by company policy: access to sensitive file '{path}' is not permitted."
            }))
            sys.exit(0)

print(json.dumps({"decision": "approve"}))
```

Register hooks in `.claude/settings.json`:
```json
{
  "hooks": {
    "PreToolUse": [{ "command": "python3 .claude/hooks/pre-tool-use.py" }]
  }
}
```

---

## Bypass Limitations

**Be honest with stakeholders about what this skill can and cannot do.**

| Threat | Skill alone | Skill + OS permissions | Skill + hooks + OS permissions |
|---|---|---|---|
| Agent accidentally does harmful action | Blocked | Blocked | Blocked |
| Naive user asks agent to bypass | Blocked | Blocked | Blocked |
| User edits skill file | ❌ Bypassed | Blocked (read-only) | Blocked |
| User deletes skill file | ❌ Bypassed | Blocked (no write) | Blocked |
| User runs shell directly (not via agent) | ❌ Not in scope | ❌ Not in scope | ❌ Not in scope |
| User modifies hook file | ❌ Bypassed | Blocked (read-only) | Blocked |
| Admin override file tampered | ❌ Bypassed | Blocked (admin-only write) | Blocked |

**Key takeaway:** For meaningful security, combine:
1. This skill (advisory guidance layer)
2. OS file permissions on all skill, hook, and override files
3. Claude Code hooks (or equivalent) for tool-level enforcement
4. Least-privilege OS accounts on shared stations (standard IT practice)

This stack does not replace: network-level controls, EDR/antivirus, OS sandboxing, or vault-based secret management.

---

## Rule Drafting Workflow

When asked to create or update guardrails:

1. Run through Step 0 questions above.
2. Identify the deployment target and role set.
3. Draft the smallest useful rule set per role.
4. Include examples of triggering actions.
5. Specify admin override format if needed.
6. Output using the template below.
7. State clearly what is not enforced.

---

## Output Template

```markdown
## Guardrail Summary
<one-paragraph summary of what is being controlled and for whom>

## Deployment Target
- App(s): <Claude Code / Cursor / both / all>
- Scope: <personal / project / org-wide>
- Admin override file: <path or N/A>
- Audit log: <path or N/A>

## Role Profiles
<list each role with Deny / Ask / Monitor / Allow>

## Blocking Message
<customize the ⛔ message if needed>

## Admin Overrides In Effect
<list any pre-approved exceptions>

## Files To Create Or Update
- `<path>`: <purpose>

## Rollout Plan
- Deployment method: <git / MDM / script / manual>
- File permissions: <commands to set>
- Hook registration: <yes/no — location>
- Audit log forwarding: <yes/no — destination>

## Limitations
<what this does not enforce — be specific>
```

---

## Safety Notes

- Do not install MCP servers, hooks, or persistent services without explicit user (admin) approval.
- For third-party enforcement tools, review source before installing; use checksum verification and pilot environments.
- Admin override files must be admin-writable only. If they can be edited by users, the override system is compromised.
- Audit logs should be append-only where possible; forward to a remote SIEM to prevent local tampering.
