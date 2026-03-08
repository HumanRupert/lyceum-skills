# lyceum-auth CLI Reference

## lyceum auth status

Check current authentication state.

```
lyceum auth status
```

**Output fields:**
- API base URL
- Dashboard URL
- Auth status (`authenticated` / `not authenticated`)
- Current user email (if authenticated)

**Exit codes:**
- `0` — authenticated
- `1` — not authenticated or error

---

## lyceum auth login

Authenticate with Lyceum Cloud.

```
lyceum auth login [--manual] [--api-key <key>]
```

| Flag | Description |
|---|---|
| _(no flags)_ | Opens browser-based OAuth flow |
| `--manual` | Skips browser, requires `--api-key` |
| `--api-key <key>` | API key to authenticate with (use with `--manual`) |

**Recommended for agents:** `lyceum auth login --manual --api-key $LYCEUM_API_KEY`

**API key source:** https://dashboard.lyceum.technology

---

## lyceum auth logout

Remove stored credentials.

```
lyceum auth logout
```

No flags. Wipes the stored session. The user must log in again before using any
other Lyceum commands.

---

## Environment variables

| Variable | Required | Description |
|---|---|---|
| `LYCEUM_API_KEY` | For `--manual` login | API key from dashboard.lyceum.technology |

---

## openclaw.json: env injection

OpenClaw reads `LYCEUM_API_KEY` from the skill's `env` block in `openclaw.json`:

```json
{
  "skills": {
    "entries": {
      "lyceum-auth": {
        "enabled": true,
        "env": {
          "LYCEUM_API_KEY": "your-api-key-here"
        }
      }
    }
  }
}
```

The auto-install hook runs `pip install lyceum-cli --quiet` on first use.
