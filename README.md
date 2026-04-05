# Universal AI Agent Memory & Tracking System

A portable framework for AI agents to maintain context, track changes, ensure rollback capability, and eliminate operational gaps.

## What This Is

This is NOT a specific tool or application. It's a **methodology and file structure** that any AI agent can adopt to operate reliably in any environment.

Based on the Hermes KB system that has been validated in production deployments.

## Why Use This

Without a system like this, AI agents:
- Lose context between sessions
- Repeat mistakes
- Miss edge cases
- Can't rollback when things go wrong
- Produce undocumented changes

With this system, AI agents:
- Have continuous memory across sessions
- Always know the current state
- Can rollback any change
- Document everything automatically
- Never lose context

## Quick Start

1. Copy this directory to your project
2. Read `03-QUICKSTART.md`
3. Customize `02-TEMPLATES/agent-contract.md` for your environment
4. Initialize your first state snapshot

## Directory Structure

```
universal-agent-memory-system/
├── 01-UNIVERSAL-PROMPT.md      # Core methodology
├── 02-TEMPLATES/               # Ready-to-use templates
│   ├── agent-contract.md       # Agent rules
│   ├── task-execution.md        # Task logging
│   ├── rollback.md              # Rollback procedure
│   ├── validation-checklist.md  # Pre/post checks
│   ├── state-snapshot.md        # Current truth
│   ├── facts-ledger.md          # Verified facts
│   └── change-timeline.md       # History
├── 03-QUICKSTART.md            # 5-minute setup
└── README.md                   # This file
```

## Key Principles

1. **Everything is logged** - No assumption left unrecorded
2. **State is captured** - Before and after every mutation
3. **Rollback is guaranteed** - Every change has a documented undo path
4. **Context never dies** - Cross-session memory via structured files
5. **Validation is mandatory** - No mutation without verification

## For Different Use Cases

### Software Development
- Track feature branches and deployments
- Document configuration changes
- Maintain rollback procedures for migrations

### System Administration
- Capture server state snapshots
- Document infrastructure changes
- Track credential rotations

### Data Science
- Log experiment parameters
- Track model versions
- Document data pipeline changes

### Any Project
- Maintain project context
- Track decisions and rationale
- Ensure reproducibility

## Integration Points

### With Claude Code
Copy `02-TEMPLATES/agent-contract.md` to your project root as `AGENTS.md`.

### With GitHub Copilot
Add to `.github/copilot-instructions.md`.

### With Cursor Rules
Add to `.cursor/rules/`.

### With Kilo
Add to `.kilo/instructions.md`.

### With Any Agent
Simply have the agent read `01-UNIVERSAL-PROMPT.md` before operating.

## Maintenance

- Review state snapshots weekly
- Audit facts monthly
- Archive old timeline entries quarterly
- Update contracts when processes change

## Contributing

Improvements welcome! Please:
1. Maintain backward compatibility
2. Test templates in real scenarios
3. Document any new patterns discovered
4. Keep the methodology simple and universal

## License

MIT - Use freely, modify as needed, share widely.

---

**Philosophy**: The best AI agent is one that leaves the system in better shape than it found it, with complete documentation of what was done and how to undo it.
