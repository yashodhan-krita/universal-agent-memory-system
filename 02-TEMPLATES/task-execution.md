# Task Execution Template

Use this template for every non-trivial task.

---

## Task: [TITLE]

**Started:** [ISO-8601]
**Agent:** [AGENT_NAME]
**Status:** IN_PROGRESS

---

## Pre-Flight

### State Capture
- [ ] Current commit: `________`
- [ ] Service status: ________
- [ ] Config snapshot: [PATH]

### Rollback Plan
- Rollback command: `________`
- Rollback commit: `________`
- Backup location: `________`

### Validation Plan
- [ ] Health check: `________`
- [ ] Status check: `________`
- [ ] Functional test: `________`

---

## Execution

### Step 1: [DESCRIPTION]
```bash
[COMMAND]
```

### Step 2: [DESCRIPTION]
```bash
[COMMAND]
```

---

## Post-Execution Validation

- [ ] Health check passed: ________
- [ ] Status check passed: ________
- [ ] Functional test passed: ________

### Issues Found
- ________

---

## State Updates

### Updated Files
- [ ] MEMORY/state/current.md
- [ ] MEMORY/history/timeline.md
- [ ] MEMORY/facts/ledger.yaml

### Timeline Entry
```markdown
- [DATE]: [CATEGORY] - [Summary]
  - Commit: [HASH]
  - Rollback: [HASH]
```

### New Facts (if any)
```yaml
- fact_id: [PREFIX-NNN]
  statement: "[Statement]"
  source: [This file]
  last_verified: [DATE]
  confidence: high
  owner: [Party]
```

---

## Completion

**Completed:** [ISO-8601]
**Status:** COMPLETED | FAILED | ROLLED_BACK

### Rollback Executed
- [ ] Yes
- [ ] No

### Notes
________
