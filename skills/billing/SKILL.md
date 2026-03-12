---
name: billing
description: >
  Manage Lyceum Cloud billing: check credit balance, purchase credits, and view
  usage history. Use this skill when the user wants to know their credit balance,
  buy more credits, see how much a past execution cost, or audit billing activity.
  Triggers on: "check my credits", "how many credits do I have", "buy credits",
  "purchase credits", "billing history", "execution cost", "how much did that cost",
  "billing activity", or any billing or credits question on Lyceum.
license: MIT
compatibility: Requires curl and LYCEUM_API_KEY env var.
metadata:
  openclaw:
    requires:
      env:
        - LYCEUM_API_KEY
      bins:
        - curl
---

# Lyceum Billing

Check credit balance, purchase credits, and view usage history on Lyceum Cloud.

## API key check

Before running any command, verify `LYCEUM_API_KEY` is set:

```bash
echo $LYCEUM_API_KEY
```

If empty, add it to `~/.claude/settings.json` under the `env` key and restart Claude Code:

```json
{
  "env": {
    "LYCEUM_API_KEY": "lk_xxxxxxxxxxxxxxxx"
  }
}
```

Get your API key at https://dashboard.lyceum.technology.

## Check credit balance

```bash
curl -s https://api.lyceum.technology/api/v2/external/billing/credits \
  -H "Authorization: Bearer $LYCEUM_API_KEY" | jq .
```

Returns available, used, remaining, and monthly free credit allocations.

## Purchase credits

```bash
curl -s -X POST https://api.lyceum.technology/api/v2/external/billing/checkout \
  -H "Authorization: Bearer $LYCEUM_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"credits_amount": 100, "success_url": "https://dashboard.lyceum.technology", "cancel_url": "https://dashboard.lyceum.technology"}' | jq .
```

The response contains a `checkout_url`. Open it in a browser to complete payment via
Stripe. Credits are added to the account automatically after successful payment.

## View execution history

```bash
# Most recent 10 executions
curl -s "https://api.lyceum.technology/api/v2/external/billing/history?limit=10&offset=0" \
  -H "Authorization: Bearer $LYCEUM_API_KEY" | jq .
```

Each record shows execution ID, duration, machine type, credits consumed, and timestamp.

## View all billing activity

```bash
# Most recent 20 activities (executions + credit purchases combined)
curl -s "https://api.lyceum.technology/api/v2/external/billing/activities?limit=20&offset=0" \
  -H "Authorization: Bearer $LYCEUM_API_KEY" | jq .
```

## Credit consumption

Credits are consumed based on machine type, execution duration, and storage usage.

| Machine | Rate |
|---|---|
| `cpu` | Lowest |
| `a100` | Medium |
| `h100` | Highest |

## Error handling

**401 Unauthorized:** `LYCEUM_API_KEY` is missing or invalid. Verify the key and re-run.

**Zero balance:** Purchase more credits before launching new executions.

**Billing support:** Contact info@lyceum.technology for billing issues.

## Additional resources

- For complete API parameters and response schemas, see [reference.md](reference.md)
- For usage examples with expected output, see [examples.md](examples.md)
