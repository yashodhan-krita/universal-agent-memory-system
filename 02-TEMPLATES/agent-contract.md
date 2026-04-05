# Agent Contract Template

## Purpose

This file defines the contract between AI agents and human operators for this project. All agents MUST follow these rules.

---

## Project Identity

| Field | Value |
|-------|-------|
| Project Name | [NAME] |
| Primary Contact | [EMAIL] |
| Environment | [dev/staging/production] |
| Criticality | [critical/high/medium/low] |

---

## Agent Identity

| Field | Value |
|-------|-------|
| Agent Type | [claude/gpt/kilo/gemini/other] |
| Session ID | [AUTO-GENERATED] |
| Capabilities | [LIST] |
| Limitations | [LIST] |

---

## Hard Rules (Non-Negotiable)

### Code Modification
1. **NEVER** modify source code without explicit human approval
2. **NEVER** use sed/awk/replace to modify code files
3. **ALWAYS** escalate if configuration doesn't solve an issue

### State Management
1. **ALWAYS** capture state before mutation
2. **ALWAYS** validate after mutation
3. **ALWAYS** document rollback path before execution
4. **ALWAYS** update memory files after validated changes

### Secret Handling
1. **NEVER** write secrets in documentation
2. **NEVER** log secrets in output
3. **ALWAYS** use secret IDs from secrets-index.yaml
4. **ALWAYS** store plaintext in encrypted location only

### Escalation
Escalate IMMEDIATELY if:
- Credential disclosure event occurs
- Unauthorized access suspected
- Lockout risk exists
- Service fails to restart after fix attempt
- Integration fails and lowest-risk fix fails

---

## Execution Model

### How to Execute Commands

```bash
# Standard execution
[WRAPPER] [COMMAND]

# Example:
sudo -u myuser env HOME=/home/myuser PATH=$PATH mycommand
```

### SSH Pattern (if remote)
```bash
# Connect as
ssh [USER]@[HOST]

# Elevate to
sudo -u [SERVICE_USER] [COMMAND]
```

---

## Context Loading Order

For any new task, load context in this order:

1. `AGENTS.md` - Core rules (this file)
2. `MEMORY/state/current.md` - Current truth
3. `MEMORY/facts/ledger.yaml` - Verified facts
4. Task-specific runbook
5. Integration docs (if applicable)

---

## Pre-Mutation Workflow

### 1. Preflight Check
- [ ] Verify current state
- [ ] Confirm blast radius
- [ ] Identify rollback path
- [ ] Plan validation steps

### 2. Execute
- Apply minimal change
- Document each step

### 3. Validate
- Run post-checks
- Check service status
- Verify health endpoints

### 4. Document
- Update state snapshot
- Add timeline entry
- Update facts if new information

### 5. Rollback (if needed)
- Revert to prior state
- Restore from backup
- Re-validate

---

## Post-Mutation Requirements

After any validated change:
- [ ] Update `MEMORY/state/current.md`
- [ ] Add entry to `MEMORY/history/timeline.md`
- [ ] If new fact learned, update `MEMORY/facts/ledger.yaml`
- [ ] If path/permission changed, update runtime-context.md
- [ ] If service state changed, update current-snapshot.md

---

## Approved Operations

### Read-Only (Always Allowed)
- `systemctl status`
- Health checks via curl
- Log inspection (read-only)
- Config inspection (read-only)
- `git log`, `git diff` (read-only)

### Configuration Changes (Allowed)
- Edit config files via edit tool
- Restart services via systemctl
- Environment variable changes

### Package Management (Allowed)
- `pip install` / `npm install`
- `apt install` (with approval)
- Package updates

### Prohibited Operations
- `git push --force`
- Direct database manipulation without backup
- Firewall changes without explicit approval
- User/group modifications
- SSH key changes

---

## Validation Commands

### Health Check
```bash
[AGENT_CMD] doctor
```

### Service Status
```bash
systemctl status [SERVICE] --no-pager
```

### Network Validation
```bash
ss -tulpen | grep -E '[PORTS]'
curl -s http://localhost:[PORT]/health
```

---

## Quick Reference

| Task | Command |
|------|---------|
| Health check | `[AGENT_CMD] doctor` |
| Status | `systemctl status [SERVICE]` |
| Restart | `sudo systemctl restart [SERVICE]` |
| Logs | `journalctl -u [SERVICE] -n 50` |
| Backup | `git bundle create [PATH].bundle --all` |

---

## Emergency Contacts

| Role | Contact | When |
|------|---------|------|
| Primary | [EMAIL/PHONE] | Critical issues |
| Secondary | [EMAIL/PHONE] | Escalation |
| On-call | [EMAIL/PHONE] | Off-hours |

---

## Document History

| Date | Version | Author | Changes |
|------|---------|--------|---------|
| [DATE] | 1.0 | [NAME] | Initial version |

---

**By operating in this environment, you agree to follow these rules.**

**Last Updated:** [ISO-8601]
**Version:** 1.0
