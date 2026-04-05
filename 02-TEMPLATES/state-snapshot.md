# State Snapshot Template

```markdown
---
title: Current State Snapshot
doc_type: state
status: active
owner: [PLATFORM_TEAM]
last_verified: [ISO-8601]
tags:
  - kb/state
  - agent/canonical
audience:
  - human
  - agent
source_of_truth: true
---

# Current State Snapshot

## Purpose

Capture known truth at a point in time. Update after every validated mutation.

## Preconditions

- Snapshot gathered during verified maintenance window.
- All services have been validated.

## System Information

### Hardware
- **OS**: [OS_NAME VERSION]
- **CPU**: [CPU_INFO]
- **Memory**: [TOTAL] (free/total breakdown)
- **Storage**: [DISK_SIZE] ([FREE] free)
- **Uptime**: [DURATION]

## Version Information

| Component | Version | Commit | Last Updated |
|-----------|---------|--------|--------------|
| [App Name] | [VERSION] | [COMMIT_HASH] | [DATE] |
| Python | [VERSION] | N/A | N/A |
| Node.js | [VERSION] | N/A | N/A |
| [Other] | [VERSION] | N/A | N/A |

## Services Status

| Service | Status | Uptime | PID | Memory |
|---------|--------|--------|-----|--------|
| [name] | active/railed | [duration] | [pid] | [mb] |
| [name] | active/failed | [duration] | [pid] | [mb] |

## Network Listeners

| Port | Service | Protocol | Status |
|------|---------|----------|--------|
| [PORT] | [SERVICE] | TCP/UDP | LISTENING |

## Integrations

| Integration | Endpoint | Auth | Status |
|------------|----------|------|--------|
| [name] | [URL] | [TYPE] | OK/FAIL |

## Configuration Highlights

### Database
- Type: [MYSQL/POSTGRES/MONGODB]
- Host: [HOST]
- Port: [PORT]

### Cache
- Type: [REDIS/MEMCACHED]
- Host: [HOST]
- Port: [PORT]

### Message Queue
- Type: [RABBITMQ/KAFKA]
- Host: [HOST]
- Port: [PORT]

## Security Status

- Firewall: [ENABLED/DISABLED/CUSTOM]
- SSL/TLS: [ENABLED with CERT-INFO]
- Secrets: [STORED_LOCATIONS]
- Last audit: [DATE]

## Known Issues

| Issue | Impact | Workaround | Status |
|-------|--------|------------|--------|
| [description] | [level] | [mitigation] | [open/resolved] |

## Backup Information

| Backup Type | Location | Frequency | Last Run |
|-------------|----------|-----------|----------|
| [type] | [path] | [schedule] | [datetime] |

## Recent Changes

See [[MEMORY/history/timeline]] for complete history.

## Validation Commands

Run these to verify current state:

```bash
# Service status
systemctl status [SERVICE]

# Health check
curl -s http://localhost:[PORT]/health

# Agent doctor
[AGENT_CMD] doctor

# Network
ss -tulpen | grep -E '[PORTS]'
```

## Last Verified

[ISO-8601] by [AGENT_NAME]

## Next Scheduled Review

[ISO-8601]
```

---

## State Update Procedure

When updating this file:

1. **DO** update `last_verified` timestamp
2. **DO** update service status table
3. **DO** update version information
4. **DO** document any new issues
5. **DO NOT** make unsubstantiated claims
6. **DO NOT** remove historical accuracy

## Validation Checklist

Before marking as verified:

- [ ] All services are `active (running)`
- [ ] Health endpoints respond correctly
- [ ] No new critical issues
- [ ] No unresolved warnings
- [ ] Backup ran successfully
- [ ] Agent doctor passes
