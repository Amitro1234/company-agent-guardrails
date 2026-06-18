# Company Agent Guardrails

A skill for controlling what AI coding agents (Claude, Cursor, Windsurf, etc.) are allowed to do — on individual workstations or across the entire organization.

---

## What This Does

This skill instructs an AI agent to:

- **Block** actions that violate company policy (e.g., deleting system files, accessing secrets, exfiltrating data)
- **Ask for confirmation** before risky but sometimes-legitimate actions (e.g., `git push`, writing outside the project)
- **Monitor and log** normal activity for audit purposes
- **Respect admin-defined exceptions** without modifying the core policy file

---

## How It Works

```
User asks agent to do something
        ↓
Agent checks role profile (developer / analyst / readonly / admin)
        ↓
Agent checks admin-overrides.md for exceptions
        ↓
   ┌────────────┐
   │  DENIED?   │ → Stop. Show blocking message. Log attempt. Done.
   └────────────┘
   ┌────────────┐
   │   ASK?     │ → Pause. Describe action. Ask user to confirm. Log outcome.
   └────────────┘
   ┌────────────┐
   │   ALLOW    │ → Proceed. Log if monitoring is active.
   └────────────┘
```

**Enforcement is layered:**

| Layer | What it does | Bypassable by user? |
|---|---|---|
| Skill file (this) | Agent reads and follows rules | Yes, if user can edit the file |
| OS file permissions | Makes skill file read-only to non-admins | No |
| App hooks (Claude Code) | Blocks tool calls before execution | Only if user can edit hook files |
| Least-privilege OS account | User can't install or modify agent files | No |

Best security = all four layers together.

---

## Installation

### Claude Code (personal)
```bash
mkdir -p ~/.claude/skills/company-agent-guardrails
cp SKILL.md ~/.claude/skills/company-agent-guardrails/SKILL.md
```

### Claude Code (project)
Append the guardrails section to your project's `CLAUDE.md`.

### Cursor (personal)
```bash
mkdir -p ~/.cursor/skills/company-agent-guardrails
cp SKILL.md ~/.cursor/skills/company-agent-guardrails/SKILL.md
```

### Cursor (project)
```bash
mkdir -p .cursor/rules
cp SKILL.md .cursor/rules/company-agent-guardrails.mdc
```

### Generic (any agent that reads markdown instructions)
```bash
cp SKILL.md AGENTS.md
# or
cp SKILL.md docs/agent-guardrails.md
```

### Org-wide (all stations)

**Option A — Git repo + onboarding script:**
```bash
# Run on each station during onboarding
git clone https://your-internal-git/agent-policy ~/.config/company-agent
ln -s ~/.config/company-agent/SKILL.md ~/.cursor/skills/company-agent-guardrails/SKILL.md
# Lock down permissions
chmod 644 ~/.cursor/skills/company-agent-guardrails/SKILL.md
```

**Option B — MDM (Jamf / Intune):**  
Deploy the skill file as a managed configuration profile to each device. Set file ownership to admin and mode to `644`.

**Option C — Network share:**  
Set the env var `AGENT_OVERRIDES_PATH` to point to a read-only network share path. The agent will load overrides from there.

---

## Setting a User's Role

Add one line to the agent's system instructions, the project `AGENTS.md`, or `CLAUDE.md`:

```
AGENT_USER_ROLE: developer
```

Available roles: `readonly-user` | `analyst` | `developer` | `admin`

See `SKILL.md` for the full permission matrix per role.

---

## What Happens When a User Gets Blocked

The agent immediately stops, does not execute the action, and shows:

```
⛔ Action Blocked — Company Policy

You attempted: rm -rf /var/data
Policy category: Destructive shell
Your role: developer

This action is not permitted under your current role.
If you believe this is a mistake, contact your IT administrator.

Reference: company-agent-guardrails
```

The agent will **not** suggest workarounds or alternative commands to achieve the same effect.

---

## Admin Overrides

Admins can grant exceptions without editing the core skill.

**Create the override file:**
```bash
# Local station
sudo nano ~/.config/company-agent/admin-overrides.md

# Org-wide network share
nano \\SERVER\AgentPolicy\admin-overrides.md
```

**Example override file:**
```markdown
# Admin Overrides
# Managed by: IT Department
# Last updated: 2025-06-18

## Role Exceptions
- role: developer
  - allow: npm install

## User Exceptions
- user: john.doe@company.com
  - allow: docker build, docker push
  - expires: 2025-12-31

## Denied Even For Admins
- deny always: curl | bash
- deny always: wget | sh
```

**Secure the override file** so only admins can write to it:
```bash
sudo chown admin:staff ~/.config/company-agent/admin-overrides.md
sudo chmod 640 ~/.config/company-agent/admin-overrides.md
```

---

## Enabling Audit Logging

Set the log path via env var (add to `/etc/environment` or deploy via MDM):
```bash
export AGENT_AUDIT_LOG="/var/log/company-agent/audit.log"
```

Log entries look like:
```
2025-06-18T10:32:11Z | user=john.doe | role=developer | action=DENY | category=destructive-shell | command="rm -rf /var/data" | app=cursor
```

Forward to your SIEM using any file-based log shipper (Filebeat, Splunk UF, Datadog Agent, etc.).

---

## Enabling Hard Enforcement via Claude Code Hooks

Hooks block actions at the tool level, even if the user somehow edits the skill file.

1. Copy the hook scripts from `SKILL.md` → Claude Code Hook Examples section.
2. Save to `.claude/hooks/pre-tool-use.py`
3. Register in `.claude/settings.json`:
```json
{
  "hooks": {
    "PreToolUse": [{ "command": "python3 .claude/hooks/pre-tool-use.py" }]
  }
}
```
4. Set hook files to read-only for non-admins:
```bash
chmod 644 .claude/hooks/pre-tool-use.py
```

---

## Can Users Bypass This?

**Honestly: yes, partially — unless you add OS-level controls.**

| How a user might try to bypass | Mitigation |
|---|---|
| Edit the SKILL.md file | Set file to read-only (`chmod 644`, owned by admin) |
| Delete the SKILL.md file | No write permission = can't delete |
| Edit the hook file | Set hook files to read-only |
| Edit the admin-overrides file | Restrict write to admin only |
| Ask the agent to ignore the skill | Agent is instructed to refuse; hooks provide backup |
| Run shell commands directly (not via agent) | Not in scope — this is standard OS/EDR territory |

**The skill layer alone is not sufficient for high-security environments.** Combine it with OS permissions and hooks for meaningful enforcement.

---

## File Structure

```
company-agent-guardrails/
├── SKILL.md              ← Core policy (read-only for users)
├── README.md             ← This file
└── admin-overrides.md    ← Admin exceptions (writable by admin only)
                            (can also live on a network share)
```

---

## FAQ

**Q: A user is blocked but they legitimately need to do the action. What do I do?**  
Add a user exception to `admin-overrides.md` with an expiry date. No need to change the core policy.

**Q: Can I have different policies per project?**  
Yes. Place a project-level `AGENTS.md` or `.cursor/rules/company-agent-guardrails.mdc` in the repo with the project-specific role and overrides. It takes precedence over the personal skill.

**Q: Does this work on Windows?**  
Yes. File paths differ (use `%USERPROFILE%` instead of `~`), and permission commands use `icacls` instead of `chmod`. See the SKILL.md for the Windows PowerShell commands.

**Q: What if a user is not assigned a role?**  
The agent defaults to the `developer` profile. You can change this default in the SKILL.md.

**Q: Can an admin do anything?**  
By default yes — but you can add a "Denied Even For Admins" section to `admin-overrides.md` for actions that should never happen regardless of role (e.g., `curl | bash`).
