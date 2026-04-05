# Rollback Procedure Template

---

## Rollback: [DESCRIPTION]

**Triggered:** [ISO-8601]
**Agent:** [AGENT_NAME]

### Trigger Conditions Met
- [ ] [Condition 1]
- [ ] [Condition 2]

---

## Affected Components

| Component | Version Before | Version After |
|-----------|----------------|---------------|
| [name] | [version] | [version] |

---

## Rollback Procedure

### Step 1: Stop Service
```bash
sudo systemctl stop [SERVICE_NAME]
```

### Step 2: Restore Code
```bash
cd [REPO_DIR]
git reset --hard [COMMIT_HASH]
```

### Step 3: Restore Configuration
```bash
cp [BACKUP_DIR]/config.yaml [CONFIG_DIR]/
cp [BACKUP_DIR]/.env [CONFIG_DIR]/ 2>/dev/null || true
```

### Step 4: Restore Packages (if needed)
```bash
# Python
pip install -r requirements.txt

# Node
npm install
```

### Step 5: Start Service
```bash
sudo systemctl start [SERVICE_NAME]
sleep 5
```

---

## Validation

### Service Status
```bash
systemctl status [SERVICE_NAME] --no-pager
# Expected: active (running)
```

### Health Check
```bash
[HEALTH_CHECK_COMMAND]
# Expected: [EXPECTED_OUTPUT]
```

### Functional Test
```bash
[FUNCTIONAL_TEST_COMMAND]
# Expected: [EXPECTED_RESULT]
```

---

## Post-Rollback State

- Rollback commit: [COMMIT_HASH]
- Service status: [STATUS]
- Health check: [RESULT]
- Functional test: [RESULT]

---

## Timeline Entry

```markdown
- [DATE]: ROLLBACK - [Description]
  - Rolled back from: [BAD_COMMIT]
  - Rolled back to: [GOOD_COMMIT]
  - Trigger: [REASON]
  - Validated: [YES/NO]
```

---

## Lessons Learned

### Root Cause
________

### Prevention
________

### Documentation Updates Needed
- [ ] MEMORY/state/current.md
- [ ] MEMORY/facts/ledger.yaml
- [ ] [Other files]

---

## Completion

**Rollback Completed:** [ISO-8601]
**Fully Validated:** [YES/NO]
**Agent:** [AGENT_NAME]
