# safe-config-for-openclaw

An [OpenClaw](https://openclaw.ai) skill that enforces a safe, documentation-driven workflow for configuration changes.

## The Problem

AI agents modifying OpenClaw config can guess field names, skip validation, or apply changes without confirmation. One wrong value and your gateway is down.

## What This Skill Does

It constrains the agent to a strict 10-step workflow:

1. **Read official docs first** - before touching any config, the agent must check the [configuration reference](https://docs.openclaw.ai/gateway/configuration-reference)
2. **Verify field legitimacy** - only documented fields are allowed, no invented config keys
3. **Read current value** - know what you're changing before you change it
4. **Preview and confirm** - show the user exactly what will change and wait for explicit confirmation
5. **Backup** - timestamped backup before every change
6. **Apply** - execute the change with correct types and flags
7. **Validate** - verify the new value and run `openclaw config validate`
8. **Log** - record every change to a JSONL history file
9. **Restart if needed** - only restart gateway when the docs say it's required
10. **Provide rollback** - always give the user a path back

## Install

Copy `SKILL.md` to your OpenClaw skills directory:

```bash
cp SKILL.md ~/.openclaw/workspace/skills/safe-config-manager/SKILL.md
```

Or clone this repo:

```bash
git clone https://github.com/joewongjc/safe-config-for-openclaw.git
cp safe-config-for-openclaw/SKILL.md ~/.openclaw/workspace/skills/safe-config-manager/SKILL.md
```

## Compatibility

- OpenClaw 2026.2.25+
- Uses `openclaw config` CLI (get/set/unset/validate/file)
- Uses `openclaw doctor --fix` for post-change health checks

## License

MIT
