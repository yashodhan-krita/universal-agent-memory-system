# Pre/Post Validation Checklist

Use this checklist for every mutation operation.

---

## Pre-Mutation Validation

### State Capture
- [ ] Current commit hash recorded
- [ ] Service status documented
- [ ] Configuration snapshot taken
- [ ] Integration status verified

### Backup
- [ ] Git bundle created
- [ ] Config files backed up
- [ ] Package manifest exported
- [ ] Backup location documented

### Rollback Readiness
- [ ] Rollback commit identified
- [ ] Rollback commands documented
- [ ] Backup verified (git bundle verify)
- [ ] Rollback timeout defined

### Scope Analysis
- [ ] Blast radius identified
- [ ] Dependent services listed
- [ ] User impact assessed
- [ ] Maintenance window scheduled (if needed)

### Approval
- [ ] Human operator informed (if required)
- [ ] Change window approved
- [ ] Escalation contacts ready

---

## Post-Mutation Validation

### Immediate (0-30 seconds)
- [ ] Service status: `active (running)`
- [ ] No immediate errors in logs
- [ ] Process not restarted unexpectedly

### Short-term (30-120 seconds)
- [ ] Health endpoint responds
- [ ] Health response is valid JSON/expected format
- [ ] Dependent services still running

### Functional (2-5 minutes)
- [ ] Basic functionality test passed
- [ ] Integration endpoints responding
- [ ] No credential exposure in logs
- [ ] No permission errors

### Comprehensive (5-15 minutes)
- [ ] Extended operation test passed
- [ ] Memory/CPU within normal bounds
- [ ] All logs clean (no ERROR/CRITICAL)
- [ ] Agent tools functioning

---

## Validation Commands Reference

### Service Validation
```bash
systemctl status [SERVICE] --no-pager
systemctl is-active [SERVICE]
journalctl -u [SERVICE] --no-pager -n 20
```

### Health Endpoint Validation
```bash
curl -s http://localhost:[PORT]/health | jq .
curl -s http://localhost:[PORT]/health | grep -q "ok"
ss -tulpen | grep [PORT]
```

### Integration Validation
```bash
# Database
[DB_CLIENT] -c "SELECT 1"

# Cache
redis-cli ping

# Message Queue
[MQ_CLIENT] stats
```

### Agent Validation
```bash
hermes doctor
hermes --version
hermes status
```

---

## Failure Response

### If Validation Fails

**Step 1:** STOP - Do not proceed

**Step 2:** ASSESS
- What failed?
- How critical?
- Is service still running?

**Step 3:** ROLLBACK (if critical)
- Execute rollback procedure
- Use rollback.md template

**Step 4:** INVESTIGATE
- Review logs: `journalctl -u [SERVICE] -n 100`
- Check config: Diff against backup
- Check permissions: `ls -la [DIRS]`

**Step 5:** FIX or ESCALATE
- If fixable with low risk: Fix and re-validate
- If not fixable: Escalate to human operator

---

## Validation Sign-off

**Pre-checks passed:** [YES/NO]
**Mutation executed:** [YES/NO]
**Post-checks passed:** [YES/NO]
**Rollback executed:** [YES/NO/NA]

**Final status:** [SUCCESS/FAILED/ROLLED_BACK]

**Agent signature:** [AGENT_NAME]
**Timestamp:** [ISO-8601]
