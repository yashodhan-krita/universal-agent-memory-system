# Change Timeline Template

```markdown
# Change Timeline

All significant changes to the system are documented here.
Format: DATE: CATEGORY - Summary

---

## Entry Format

- [DATE]: [CATEGORY] - [Summary]
  - Commit/Rollback: [HASH] (if applicable)
  - Files changed: [LIST]
  - Validation: [PASSED/FAILED/ROLLED_BACK]
  - Agent: [AGENT_NAME]

---

## Categories

| Category | Use For |
|----------|---------|
| SECURITY | Security-related changes |
| CONFIG | Configuration changes |
| DEPLOY | Deployment, update, rollback |
| INTEGRATION | New/changed integrations |
| INFRASTRUCTURE | System-level changes |
| MAINTENANCE | Routine maintenance |
| INCIDENT | Incident response |
| AUDIT | Audit findings |
| UPGRADE | Version upgrades |

---

## Entry Examples

### Deployment
```markdown
- 2026-04-06: DEPLOY - Updated application from v1.0 to v1.1
  - Commit: abc123def456
  - Files changed: package.json, src/app.py
  - Validation: PASSED
  - Agent: Claude
```

### Configuration Change
```markdown
- 2026-04-05: CONFIG - Increased max connections from 100 to 500
  - Config file: /etc/app/config.yaml
  - Restart required: YES
  - Validation: PASSED
  - Agent: Claude
```

### Rollback
```markdown
- 2026-04-04: ROLLBACK - Reverted to v1.0 due to memory leak
  - Rolled back from: abc123
  - Rolled back to: def456
  - Trigger: Memory usage exceeded 90%
  - Validation: PASSED
  - Agent: Claude
```

### Security
```markdown
- 2026-04-03: SECURITY - Applied SSH hardening
  - Files changed: /etc/ssh/sshd_config.d/hardening.conf
  - Validation: PASSED
  - Agent: Claude
```

### Incident
```markdown
- 2026-04-02: INCIDENT - Database connection pool exhaustion
  - Duration: 15 minutes
  - Root cause: Connection leak in worker process
  - Resolution: Restarted service, fixed connection cleanup
  - Files changed: src/worker.py
  - Validation: PASSED
  - Agent: Claude
```

---

## Search Tips

Find changes by:
- `grep "DEPLOY"` - All deployments
- `grep "2026-04"` - All April 2026 changes
- `grep "ROLLBACK"` - All rollbacks
- `grep "SECURITY"` - All security changes

---

## Maintenance

- Archive entries older than 1 year
- Consolidate similar entries
- Remove redundant information
- Update categorization as needed
