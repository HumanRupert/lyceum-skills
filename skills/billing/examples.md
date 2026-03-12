# Lyceum Billing Examples

## Check credit balance

```bash
curl -s https://api.lyceum.technology/api/v2/external/billing/credits \
  -H "Authorization: Bearer $LYCEUM_API_KEY" | jq .
```

**Output:**
```json
{
  "available": 500,
  "used": 142,
  "remaining": 358,
  "monthly_free": 50
}
```

---

## Extract just the remaining credits

```bash
curl -s https://api.lyceum.technology/api/v2/external/billing/credits \
  -H "Authorization: Bearer $LYCEUM_API_KEY" | jq .remaining
```

**Output:**
```
358
```

---

## Purchase 100 credits

```bash
curl -s -X POST https://api.lyceum.technology/api/v2/external/billing/checkout \
  -H "Authorization: Bearer $LYCEUM_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "credits_amount": 100,
    "success_url": "https://dashboard.lyceum.technology",
    "cancel_url": "https://dashboard.lyceum.technology"
  }' | jq .
```

**Output:**
```json
{
  "checkout_url": "https://checkout.stripe.com/c/pay/cs_live_...",
  "session_id": "cs_live_..."
}
```

Open `checkout_url` in a browser to complete payment. Credits are added automatically.

---

## View last 5 executions with costs

```bash
curl -s "https://api.lyceum.technology/api/v2/external/billing/history?limit=5&offset=0" \
  -H "Authorization: Bearer $LYCEUM_API_KEY" | jq .
```

**Output:**
```json
[
  {
    "id": "exec_abc123",
    "duration": 312,
    "machine_type": "a100",
    "credits_consumed": 18,
    "created_at": "2024-03-10T14:22:00Z"
  },
  {
    "id": "exec_def456",
    "duration": 45,
    "machine_type": "cpu",
    "credits_consumed": 1,
    "created_at": "2024-03-09T09:11:00Z"
  }
]
```

---

## Paginate through execution history

```bash
# First page
curl -s "https://api.lyceum.technology/api/v2/external/billing/history?limit=10&offset=0" \
  -H "Authorization: Bearer $LYCEUM_API_KEY" | jq .

# Second page
curl -s "https://api.lyceum.technology/api/v2/external/billing/history?limit=10&offset=10" \
  -H "Authorization: Bearer $LYCEUM_API_KEY" | jq .
```

---

## Look up cost for a specific execution

```bash
curl -s "https://api.lyceum.technology/api/v2/external/billing/history?limit=100&offset=0" \
  -H "Authorization: Bearer $LYCEUM_API_KEY" \
  | jq '.[] | select(.id == "exec_abc123") | {duration, machine_type, credits_consumed}'
```

**Output:**
```json
{
  "duration": 312,
  "machine_type": "a100",
  "credits_consumed": 18
}
```

---

## View all billing activity (executions + purchases)

```bash
curl -s "https://api.lyceum.technology/api/v2/external/billing/activities?limit=20&offset=0" \
  -H "Authorization: Bearer $LYCEUM_API_KEY" | jq .
```

**Output:**
```json
[
  {
    "type": "execution",
    "amount": -18,
    "created_at": "2024-03-10T14:22:00Z",
    "details": {"execution_id": "exec_abc123", "machine_type": "a100"}
  },
  {
    "type": "credit_purchase",
    "amount": 100,
    "created_at": "2024-03-08T10:00:00Z",
    "details": {"session_id": "cs_live_..."}
  }
]
```

---

## Full workflow: check balance → purchase if low → verify

```bash
# 1. Check current balance
curl -s https://api.lyceum.technology/api/v2/external/billing/credits \
  -H "Authorization: Bearer $LYCEUM_API_KEY" | jq .remaining

# 2. If low, purchase 500 credits
curl -s -X POST https://api.lyceum.technology/api/v2/external/billing/checkout \
  -H "Authorization: Bearer $LYCEUM_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"credits_amount": 500, "success_url": "https://dashboard.lyceum.technology", "cancel_url": "https://dashboard.lyceum.technology"}' \
  | jq .checkout_url

# 3. After completing payment, confirm updated balance
curl -s https://api.lyceum.technology/api/v2/external/billing/credits \
  -H "Authorization: Bearer $LYCEUM_API_KEY" | jq .remaining
```
