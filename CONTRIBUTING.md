# Contributing

These skills are packaged as a Claude Code plugin (`lyceum`) distributed via the `semantic` marketplace.
They follow the [Agent Skills](https://agentskills.io) open standard and the
[Claude Code skills](https://code.claude.com/docs/en/skills) / [plugins](https://code.claude.com/docs/en/plugins) specs.

## Repository structure

```
lyceum-skills/                    ← plugin root AND marketplace root
├── .claude-plugin/
│   ├── plugin.json               ← plugin manifest (name: "lyceum")
│   └── marketplace.json          ← marketplace manifest (name: "semantic")
├── skills/
│   ├── <name>/                   ← one directory per skill
│   │   ├── SKILL.md              ← Required: frontmatter + overview + key commands
│   │   ├── reference.md          ← Full CLI reference — loaded on demand
│   │   └── examples.md           ← End-to-end usage examples — loaded on demand
│   └── ...
├── CONTRIBUTING.md
└── README.md
```

Skills are namespaced under the plugin name: `/lyceum:<name>`.

## Adding a new skill

1. Create a folder under `skills/` with a lowercase hyphenated short name: `skills/<name>/`
2. Add three files: `SKILL.md`, `reference.md`, `examples.md`
3. Update the skills table in `README.md`

## Skill structure

Every skill directory must contain three files:

```
skills/<name>/
├── SKILL.md       # Required: frontmatter + overview + key commands
├── reference.md   # Full CLI reference — loaded on demand
└── examples.md    # End-to-end usage examples — loaded on demand
```

This follows the progressive disclosure model: descriptions load at startup,
`SKILL.md` body loads on trigger, and `reference.md`/`examples.md` load only
when Claude needs deeper detail.

## SKILL.md format

```yaml
---
name: <name>           # Must match the directory name. No "lyceum-" prefix.
description: >
  One or two sentences. What does this skill do and when should it trigger?
  Be specific about trigger phrases. Be slightly pushy — the agent tends to
  undertrigger skills. (Max 1024 characters)
license: MIT
compatibility: Requires lyceum CLI. Install with: pip install lyceum-cli
metadata:
  openclaw:
    requires:
      bins:
        - lyceum   # or other required binaries
---

# Skill Title

Overview and key commands (keep under 500 lines).

## Additional resources

- For complete CLI flags and options, see [reference.md](reference.md)
- For usage examples with expected output, see [examples.md](examples.md)
```

### Frontmatter fields

Per the [agentskills.io specification](https://agentskills.io/specification):

| Field | Required | Notes |
|---|---|---|
| `name` | Yes | Max 64 chars. Lowercase letters, numbers, hyphens only. Must match the directory name. No `lyceum-` prefix. |
| `description` | Yes | Max 1024 chars. Describe what it does AND when to use it. Include trigger phrases. |
| `license` | No | Use `MIT` (matches this repo's license) |
| `compatibility` | No | Document system requirements (binaries, env vars, network needs) |
| `metadata` | No | Arbitrary metadata. We use `metadata.openclaw` for OpenClaw client configuration. |
| `allowed-tools` | No | Space-delimited list of pre-approved tools (experimental) |

Claude Code also supports these additional fields:

| Field | Notes |
|---|---|
| `disable-model-invocation: true` | Prevent Claude from auto-triggering. Use for side-effect operations (auth, deploy). |
| `user-invocable: false` | Hide from the `/` menu; only Claude can invoke. |
| `argument-hint` | Autocomplete hint, e.g. `[model-id]` or `[script] [machine]` |
| `context: fork` | Run the skill in an isolated subagent context |

## Plugin manifests

### `.claude-plugin/plugin.json`

Defines the plugin identity. `name` is the namespace for all skills.

```json
{
  "name": "lyceum",
  "description": "...",
  "version": "1.0.0",
  "author": { "name": "...", "url": "..." },
  "homepage": "...",
  "repository": "...",
  "license": "MIT",
  "keywords": [...]
}
```

Bump `version` on every release so installed plugins auto-update.

### `.claude-plugin/marketplace.json`

Defines the marketplace catalog. Users add it with:
```
/plugin marketplace add HumanRupert/lyceum-skills
```

Then install the plugin with:
```
/plugin install lyceum@semantic
```

## Test locally

```bash
claude --plugin-dir .

# Inside Claude Code:
/help           # lists all lyceum:* skills
/lyceum:auth    # manual invocation only (disable-model-invocation: true)
/lyceum:python  # auto-invocable
```

## reference.md format

Full CLI reference for the skill. Include:
- Every subcommand
- Every flag with type, default, and description
- Output field descriptions

## examples.md format

Concrete end-to-end examples. Include:
- Real commands with realistic arguments
- Expected output (abbreviated is fine)
- Complete workflow examples combining multiple commands

## Principles

- **No opinions on machine type** unless the user has explicitly asked for a recommendation.
- **Surface billing risks clearly** for VMs and inference deployments (they bill until stopped).
- **Show full output verbatim** — do not summarize execution results unless the user asks.
- **One skill per CLI command group** — keep scope narrow and composable.
- **Cross-reference other skills** using `/lyceum:<name>` format (e.g., `/lyceum:storage`).
- **Keep `SKILL.md` under 500 lines** — move detail to `reference.md` and `examples.md`.
