---
name: auth
description: >
  Authenticate with Lyceum Cloud. Use this skill when the user needs to log in,
  check authentication status, or log out from Lyceum. Triggers on: "login to
  Lyceum", "authenticate", "check if I'm logged in", "logout", "my Lyceum
  credentials", or any time another Lyceum skill fails with an auth error.
  Also run auth status silently before any other Lyceum operation if you are
  unsure whether the session is active.
license: MIT
compatibility: Requires pip and LYCEUM_API_KEY env var. Install lyceum-cli with: pip install lyceum-cli
disable-model-invocation: true
metadata:
  openclaw:
    requires:
      env:
        - LYCEUM_API_KEY
      bins:
        - pip
    install:
      - type: shell
        run: pip install lyceum-cli --quiet
---

# Lyceum Auth

Manage authentication and credentials for Lyceum Cloud.

## Check status first

Before running any Lyceum operation, check whether already authenticated:

```bash
lyceum auth status
```

Output shows: API base URL, dashboard URL, auth status, and current user. If
authenticated, proceed. If not, log in.

## Login

```bash
# Browser-based login (opens browser, easiest for interactive use)
lyceum auth login

# API key login (for headless/agent environments -- prefer this)
lyceum auth login --manual --api-key $LYCEUM_API_KEY
```

The `LYCEUM_API_KEY` env var must be set in the user's shell profile. Use `--manual`
when running non-interactively so a browser does not attempt to open.

## Logout

```bash
lyceum auth logout
```

Removes stored credentials. User will need to login again for any subsequent
Lyceum operations.

## When auth fails mid-operation

If another skill encounters an auth error:

1. Run `lyceum auth status` to confirm the session is expired or missing
2. Re-authenticate: `lyceum auth login --manual --api-key $LYCEUM_API_KEY`
3. If the key itself is invalid, tell the user to generate a new one at
   https://dashboard.lyceum.technology and update `LYCEUM_API_KEY` in their shell profile
4. Retry the original operation

## First-time setup

If the user has not set up their API key yet:

```bash
# 1. Get API key at https://dashboard.lyceum.technology

# 2. Add to shell profile (~/.zshrc or ~/.bashrc)
echo 'export LYCEUM_API_KEY=lk_xxxxxxxxxxxxxxxx' >> ~/.zshrc
source ~/.zshrc

# 3. Authenticate
lyceum auth login --manual --api-key $LYCEUM_API_KEY
```

## Additional resources

- For complete CLI flags and options, see [reference.md](reference.md)
- For usage examples with expected output, see [examples.md](examples.md)
