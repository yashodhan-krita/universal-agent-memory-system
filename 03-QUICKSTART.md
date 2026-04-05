# Quick Start Guide

## 5-Minute Setup

### Step 1: Copy Templates

```bash
# Create memory directory structure
mkdir -p MEMORY/{state,history,facts,rollback}
mkdir -p TEMPLATES
mkdir -p CONTRACTS

# Copy core files
cp universal-agent-memory-system/01-UNIVERSAL-PROMPT.md ./
cp universal-agent-memory-system/02-TEMPLATES/*.md TEMPLATES/
cp universal-agent-memory-system/03-QUICKREF.md ./
```

### Step 2: Create Your AGENTS.md

Edit `AGENTS.md` with your specifics:

```markdown
# Agent Contract

## Identity
- Agent name: MyAgent
- Primary user: username
- Execution context: production-server

## Hard Rules (copy from template)
...

## Execution Model
- Commands MUST use: `sudo -u myuser`
- SSH as: myuser@server
- Elevate to: myuser
```

### Step 3: Initialize State

Create `MEMORY/state/current.md`:

```markdown
---
title: Current State
timestamp: 2026-04-06T00:00:00Z
agent: MyAgent
verified: 2026-04-06T00:00:00Z
---

# Current State Snapshot

## System Version
- Application: v1.0.0
- Commit: abc123def
- Last Updated: 2026-04-06

## Service Status
| Service | Status | Uptime |
|---------|--------|--------|
| myapp | active | 7d |

## Integrations
| Integration | Endpoint | Status |
|------------|----------|--------|
| api | http://localhost:8080 | OK |

## Known Issues
| Issue | Impact | Status |
|-------|--------|--------|
| None | - | - |

## Last Verified
2026-04-06T00:00:00Z
```

### Step 4: Initialize Facts Ledger

Create `MEMORY/facts/ledger.yaml`:

```yaml
version: 1
last_refreshed: 2026-04-06
facts:
  - fact_id: SYS-001
    statement: "Application runs on localhost:8080"
    source: MEMORY/state/current.md
    last_verified: 2026-04-06
    confidence: high
    owner: Platform Engineering
```

### Step 5: First Task

You're ready. Before any task:

1. Read `AGENTS.md`
2. Check `MEMORY/state/current.md`
3. Execute with rollback plan
4. Update state and timeline

## Common Patterns

### Pattern: Update Application

```bash
# 1. Pre-flight
git rev-parse HEAD > /tmp/pre-commit.txt
git bundle create /tmp/app-backup.bundle --all

# 2. Execute
git pull origin main
npm install

# 3. Validate
systemctl restart myapp
systemctl status myapp

# 4. Update memory
# Edit MEMORY/state/current.md
# Edit MEMORY/history/timeline.md
```

### Pattern: Add Integration

```bash
# 1. Document current state
# Read MEMORY/state/current.md

# 2. Add integration
# Configure, test

# 3. Validate
curl http://localhost:NEWPORT/health

# 4. Update all memory files
```

### Pattern: Debug Issue

```bash
# 1. Capture evidence
journalctl -n 100 > /tmp/debug.log

# 2. Identify root cause

# 3. Fix (with rollback plan)

# 4. Validate fix

# 5. Document in timeline and facts
```

## Checklist Quick Ref

Before any mutation:
- [ ] State captured
- [ ] Backup created
- [ ] Rollback documented
- [ ] Validation planned

After any mutation:
- [ ] Validation passed
- [ ] State updated
- [ ] Timeline entry added
- [ ] New facts recorded

Before declaring complete:
- [ ] No gaps in documentation
- [ ] No unhandled edge cases
- [ ] Next agent can continue from here
