# Facts Ledger Template

```yaml
version: 1
last_refreshed: [ISO-8601]
facts:
  - fact_id: [PREFIX-001]
    statement: "[Verifiable statement about the system]"
    source: "[File path or command that verified this]"
    last_verified: [ISO-8601]
    confidence: [high/medium/low]
    owner: "[Team or role responsible]"
  - fact_id: [PREFIX-002]
    statement: "[Another verifiable statement]"
    source: "[File path or command]"
    last_verified: [ISO-8601]
    confidence: high
    owner: "[Team]"
```

---

## Fact Categories

### System Configuration (SYS-)
System-level configuration facts.

```yaml
  - fact_id: SYS-001
    statement: "Application runs on localhost:8080"
    source: MEMORY/state/current.md
    last_verified: 2026-04-06
    confidence: high
    owner: Platform Engineering
```

### Authentication (AUTH-)
Authentication and authorization facts.

```yaml
  - fact_id: AUTH-001
    statement: "Service uses JWT for API authentication"
    source: config.yaml
    last_verified: 2026-04-06
    confidence: high
    owner: Security Engineering
```

### Integration (INT-)
Integration endpoint and connectivity facts.

```yaml
  - fact_id: INT-001
    statement: "Database accessible at db.internal:5432"
    source: config.yaml
    last_verified: 2026-04-06
    confidence: high
    owner: Platform Engineering
```

### Operations (OPS-)
Operational procedures and known behaviors.

```yaml
  - fact_id: OPS-001
    statement: "Service requires restart after config changes"
    source: 03-operations/runbook.md
    last_verified: 2026-04-06
    confidence: high
    owner: Platform Operations
```

### Known Issues (BUG-)
Documented bugs and workarounds.

```yaml
  - fact_id: BUG-001
    statement: "High memory usage during bulk imports - workaround: batch size 100"
    source: 08-troubleshooting/known-issues.md
    last_verified: 2026-04-06
    confidence: medium
    owner: Platform Engineering
```

### Security (SEC-)
Security-related facts.

```yaml
  - fact_id: SEC-001
    statement: "Secrets stored encrypted in vault at /secrets/"
    source: 04-security/README.md
    last_verified: 2026-04-06
    confidence: high
    owner: Security Engineering
```

---

## Adding a New Fact

1. Choose appropriate category prefix
2. Assign next sequential number
3. Write verifiable statement (not opinion)
4. Cite source file or command
5. Set confidence level appropriately
6. Assign owner

### Example Addition

```yaml
  - fact_id: OPS-010
    statement: "Rollback procedure requires 2-step: reset code then restart service"
    source: MEMORY/rollback/runbook.md
    last_verified: 2026-04-06
    confidence: high
    owner: Platform Operations
```

---

## Updating a Fact

When updating:

1. Keep original `fact_id`
2. Update `statement` if content changed
3. Update `last_verified` to current date
4. Adjust `confidence` if evidence changed
5. Update `source` if location changed

### Example Update

```yaml
  - fact_id: OPS-001
    statement: "Service requires restart after config changes (timeout: 30s)"
    source: MEMORY/rollback/runbook.md
    last_verified: 2026-04-07
    confidence: high
    owner: Platform Operations
```

---

## Fact Validation

A fact must be:

1. **Verifiable**: Can be confirmed by observation or command
2. **Accurate**: Matches current reality
3. **Actionable**: Relevant to operations
4. **Attributed**: Source clearly identified
5. **Owned**: Responsibility assigned

### Confidence Levels

| Level | Meaning |
|-------|---------|
| high | Verified multiple times, well-documented |
| medium | Verified once, reasonable confidence |
| low | Unverified, based on documentation or inference |

---

## Maintenance Schedule

### Weekly
- Review facts for accuracy
- Remove outdated facts
- Update `last_refreshed`

### Monthly
- Full audit of all facts
- Verify sources still exist
- Clean up orphaned facts

### Quarterly
- Complete rewrite of category sections
- Archive old facts
- Refresh confidence levels

---

## Quick Reference

| Category | Prefix | Owner |
|----------|--------|-------|
| System | SYS- | Platform Engineering |
| Auth | AUTH- | Security Engineering |
| Integration | INT- | Platform Engineering |
| Operations | OPS- | Platform Operations |
| Known Issues | BUG- | Platform Engineering |
| Security | SEC- | Security Engineering |
