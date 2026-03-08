# lyceum-auth Examples

## Check if already authenticated

```bash
lyceum auth status
```

**Output (authenticated):**
```
API URL:    https://api.lyceum.technology
Dashboard:  https://dashboard.lyceum.technology
Status:     authenticated
User:       user@example.com
```

**Output (not authenticated):**
```
Status: not authenticated
```

---

## Log in with API key (non-interactive / agent use)

```bash
lyceum auth login --manual --api-key $LYCEUM_API_KEY
```

**Output:**
```
Authenticated as user@example.com
```

---

## Log in via browser (interactive use)

```bash
lyceum auth login
```

Opens a browser window for OAuth. After approving, the terminal shows:
```
Authenticated as user@example.com
```

---

## Log out

```bash
lyceum auth logout
```

**Output:**
```
Logged out successfully
```

---

## Recover from auth error mid-workflow

Scenario: `lyceum python run train.py` fails with an authentication error.

```bash
# 1. Diagnose
lyceum auth status
# Status: not authenticated

# 2. Re-authenticate
lyceum auth login --manual --api-key $LYCEUM_API_KEY
# Authenticated as user@example.com

# 3. Retry original command
lyceum python run train.py --machine gpu.a100
```

---

## Set up API key for a new user

1. Generate key at https://dashboard.lyceum.technology
2. Add to `~/.openclaw/openclaw.json`:

```json
{
  "skills": {
    "entries": {
      "lyceum-auth": {
        "enabled": true,
        "env": {
          "LYCEUM_API_KEY": "lk_xxxxxxxxxxxxxxxx"
        }
      }
    }
  }
}
```

3. Verify:
```bash
lyceum auth login --manual --api-key $LYCEUM_API_KEY
lyceum auth status
```
