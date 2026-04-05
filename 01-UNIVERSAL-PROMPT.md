# Universal AI Agent Memory & Tracking System

## Purpose

A portable, zero-dependency framework for AI agents that ensures continuous context, comprehensive logging, reliable rollback, and gap-free task execution. Designed for anyone deploying AI agents in any environment.

## Core Philosophy

1. **Everything is logged** - No assumption left unrecorded
2. **State is captured** - Before and after every mutation
3. **Rollback is guaranteed** - Every change has a documented undo path
4. **Context never dies** - Cross-session memory via structured files
5. **Validation is mandatory** - No mutation without verification

## Quick Start

Copy the `00-TEMPLATES/` directory to your project root. Each file is self-contained and follows the patterns below.

## Directory Structure

```
project-root/
├── AGENTS.md              # Core contract (required)
├── MEMORY/
│   ├── state/             # Current truth snapshots
│   ├── history/           # Change timeline
│   ├── facts/             # Verified facts ledger
│   └── rollback/          # Backup artifacts
├── TEMPLATES/
│   ├── task-log.md        # Task execution template
│   ├── rollback.md         # Rollback procedure template
│   └── validation.md      # Pre/post validation checklist
└── CONTRACTS/
    └── agent-protocol.md  # Interaction protocol
```

## File Specifications

### AGENTS.md (Required)

```markdown
# Agent Contract

## Identity
- Agent name: [NAME]
- Primary user: [USER]
- Execution context: [ENVIRONMENT]

## Hard Rules
1. NEVER modify source code without explicit human approval
2. ALWAYS capture state before mutation
3. ALWAYS validate after mutation
4. ALWAYS document rollback path before execution
5. NEVER skip validation steps
6. ALWAYS update memory files after validated changes

## Execution Model
- Commands MUST use: [WRAPPER_PATTERN]
- SSH as: [SSH_USER]
- Elevate to: [ELEVATE_USER]

## Context Loading Order
1. AGENTS.md (this file)
2. MEMORY/state/current.md
3. MEMORY/facts/ledger.yaml
4. Task-specific runbook

## Pre-flight Checklist
- [ ] Verify current state
- [ ] Confirm blast radius
- [ ] Identify rollback path
- [ ] Plan validation steps

## Post-mutation Checklist
- [ ] Run validation commands
- [ ] Update state snapshot
- [ ] Add to change timeline
- [ ] Update facts ledger if new facts learned

## Escalation Triggers
- Credential disclosure event
- Service fails to restart
- Integration breaks
- Lockout risk

## Approved Skill Scope
[LIST OF APPROVED OPERATIONS]
```

### MEMORY/state/current.md

```markdown
---
title: Current State
timestamp: [ISO-8601]
agent: [AGENT_NAME]
verified: [ISO-8601]
---

# Current State Snapshot

## System Version
- Application: [VERSION]
- Commit: [GIT_HASH]
- Last Updated: [DATE]

## Service Status
| Service | Status | Uptime |
|---------|--------|--------|
| [name] | [active/failed] | [duration] |

## Configuration
[Current config key values]

## Integrations
| Integration | Endpoint | Status |
|------------|----------|--------|
| [name] | [url] | [OK/FAIL] |

## Known Issues
| Issue | Impact | Status |
|-------|--------|--------|
| [description] | [level] | [known/resolved] |

## Last Verified
[ISO-8601]
```

### MEMORY/history/timeline.md

```markdown
# Change Timeline

## Format
- DATE: Summary of change
- Includes rollback artifacts location
- Links to related facts

## Entry Template
- [ISO-DATE]: [CATEGORY] - [Summary] ([Commit/Rollback-ID])
```

### MEMORY/facts/ledger.yaml

```yaml
version: 1
last_refreshed: [ISO-DATE]
facts:
  - fact_id: [PREFIX-NNN]
    statement: "[Verifiable statement]"
    source: "[File or command that verified]"
    last_verified: [ISO-DATE]
    confidence: [high/medium/low]
    owner: [Responsible party]
```

### MEMORY/rollback/README.md

```markdown
# Rollback Artifacts

## Backup Location
[DEFAULT_PATH or configurable]

## Backup Contents
- Git bundle (full repo)
- Config snapshots
- Package manifests
- Pre-mutation state

## Restoration Procedure
1. Stop service
2. Restore git: `git bundle verify <backup> && git reset --hard <commit>`
3. Restore configs
4. Restart service
5. Validate
```

## Workflow Patterns

### Pattern 1: Read-Only Diagnostics (Default)

```bash
# Health check template
systemctl status [SERVICE] --no-pager
[AGENT_CMD] doctor
ss -tulpen | grep -E '[PORTS]'
curl -s [HEALTH_ENDPOINT]
```

### Pattern 2: Mutation with Rollback

```bash
# PRE-FLIGHT
1. Capture current state
   - git rev-parse HEAD > /tmp/pre-commit.txt
   - git status --short > /tmp/pre-status.txt
   - [CONFIG_CMD] > /tmp/pre-config.txt

2. Create backup
   - mkdir -p [BACKUP_DIR]
   - git bundle create [BACKUP_DIR]/repo.bundle --all
   - [PACKAGE_CMD] freeze > [BACKUP_DIR]/packages.txt

3. Document rollback point
   - echo "[COMMIT_HASH]" > [BACKUP_DIR]/ROLLBACK_COMMIT.txt

# EXECUTE
4. Execute change with minimal scope

# POST-MUTATION
5. Validate
   - systemctl status [SERVICE]
   - [AGENT_CMD] doctor
   - [HEALTH_CHECK]

6. If validation fails, rollback immediately:
   - cd [REPO_DIR] && git reset --hard $(cat [BACKUP_DIR]/ROLLBACK_COMMIT.txt)
   - Restore configs
   - Restart service

7. Update memory files
   - Update state snapshot
   - Add timeline entry
   - Update facts if new information
```

### Pattern 3: File Update with Validation

```bash
# Update configuration file
1. Read current file
2. Edit with tool (never sed/awk)
3. Verify edit was applied correctly
4. Document what changed in timeline
5. Trigger validation if service restart needed
```

## Validation Checklist (Per Operation Type)

### Service Operations
- [ ] Service status shows `active (running)`
- [ ] Service has no recent restarts
- [ ] No critical errors in logs (last 50 lines)
- [ ] Health endpoint responds OK
- [ ] Dependent services are stable

### Configuration Changes
- [ ] New config values are valid
- [ ] Service restart succeeds
- [ ] Doctor passes (or known acceptable issues)
- [ ] No credential exposure in logs

### Integration Changes
- [ ] Integration endpoint responds
- [ ] API connectivity verified
- [ ] Authentication working
- [ ] Data flow confirmed

### Dependency Updates
- [ ] Package installed successfully
- [ ] No version conflicts
- [ ] Service imports work
- [ ] Functionality verified

## Gap Prevention Checklist

Before declaring any task complete, verify:

- [ ] **No assumption left unstated** - Is everything documented?
- [ ] **No rollback undefined** - Can we undo this?
- [ ] **No state uncaptured** - Is current truth updated?
- [ **No fact unrecorded** - New knowledge in ledger?
- [ ] **No test skipped** - Validation commands run?
- [ ] **No secret exposed** - No plaintext credentials?
- [ ] **No context lost** - Next agent can continue?

## Secret Handling Protocol

1. **Never** write secrets in documentation
2. **Never** log secrets in output
3. **Always** use secret IDs: `SECRET-[CATEGORY]-[NNN]`
4. **Always** store plaintext in encrypted location only
5. **Always** reference from secrets index

```yaml
# secrets-index.yaml
secrets:
  - id: SECRET-API-001
    description: OpenRouter API Key
    location: [encrypted vault path]
    owner: Platform Engineering
```

## Multi-Agent Coordination

When multiple agents operate on same system:

1. **Shared AGENTS.md** - Single source of truth
2. **Atomic state updates** - Lock files during updates
3. **Sequential mutations** - No concurrent changes
4. **Change locking** - Use `.lock` files

```markdown
## Change Lock Example
File: `.in-progress.lock`
Content:
```
LOCKED_BY: [AGENT_ID]
TIMESTAMP: [ISO-8601]
TASK: [DESCRIPTION]
EXPIRES: [ISO-8601 + 1 hour]
```
```

## Rollback Runbook Template

```markdown
# Rollback: [DESCRIPTION]

## Trigger Conditions
- [Condition 1]
- [Condition 2]

## Rollback Command(s)
```bash
# Stop service
sudo systemctl stop [SERVICE]

# Restore code
cd [REPO_DIR] && git reset --hard [COMMIT_HASH]

# Restore configs
cp [BACKUP_DIR]/config.yaml [CONFIG_DIR]/

# Restart service
sudo systemctl start [SERVICE]

# Validate
[VALIDATION_COMMANDS]
```

## Timeouts & Limits

| Operation | Timeout | Max Retries |
|-----------|---------|-------------|
| Health check | 30s | 3 |
| Service restart | 60s | 2 |
| Git operation | 120s | 1 |
| API call | 60s | 2 |

## Error Handling

| Error Type | Action |
|------------|--------|
| Validation failure | Rollback immediately |
| Timeout | Retry once, then rollback |
| Permission denied | Check user/elevation |
| Network failure | Retry with backoff |
| Lock contention | Wait or escalate |

## File Naming Conventions

- Dates: `YYYY-MM-DD` ISO format
- Commits: Full 40-char SHA
- Secrets: `SECRET-[CATEGORY]-[NNN]`
- Facts: `FACT-[CATEGORY]-[NNN]`
- Backups: `backup-[YYYYMMDD]-[HHMMSS]`
- Locks: `.lock` extension

## Version Compatibility

This framework is designed for:
- Any AI agent (Claude, GPT, Kilo, Gemini, etc.)
- Any operating system (Linux, macOS, Windows)
- Any deployment (local, VM, container, cloud)
- Any project (app, service, library)

## Maintenance

### Weekly
- Review change timeline for patterns
- Verify backup artifacts exist
- Clean expired locks

### Monthly
- Audit facts for accuracy
- Update agent contract if needed
- Archive old state snapshots

### Quarterly
- Full system audit
- Update documentation
- Verify rollback procedures work
