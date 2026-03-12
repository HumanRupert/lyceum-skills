# Lyceum Billing API Reference

Base URL: `https://api.lyceum.technology/api/v2/external`

All requests require:

```
Authorization: Bearer $LYCEUM_API_KEY
```

---

## GET /billing/credits

Return the account's credit balance.

```
GET /billing/credits
```

### Response

| Field | Type | Description |
|---|---|---|
| `available` | number | Total credits available |
| `used` | number | Credits used to date |
| `remaining` | number | Credits remaining |
| `monthly_free` | number | Free credits allocated per month |

---

## POST /billing/checkout

Create a Stripe checkout session to purchase credits.

```
POST /billing/checkout
Content-Type: application/json
```

### Request body

| Field | Type | Required | Description |
|---|---|---|---|
| `credits_amount` | number | Yes | Number of credits to purchase |
| `success_url` | string | Yes | URL to redirect to after successful payment |
| `cancel_url` | string | Yes | URL to redirect to if payment is cancelled |

### Response

| Field | Type | Description |
|---|---|---|
| `checkout_url` | string | Stripe checkout URL — open in browser to complete payment |
| `session_id` | string | Stripe session ID |

Credits are added to the account automatically after successful payment.

---

## GET /billing/history

List execution records with credit costs.

```
GET /billing/history?limit=<n>&offset=<n>
```

### Query parameters

| Parameter | Default | Description |
|---|---|---|
| `limit` | 10 | Number of records to return |
| `offset` | 0 | Number of records to skip (for pagination) |

### Response fields (per record)

| Field | Type | Description |
|---|---|---|
| `id` | string | Execution ID |
| `duration` | number | Execution duration in seconds |
| `machine_type` | string | Machine used (`cpu`, `a100`, `h100`) |
| `credits_consumed` | number | Credits charged for this execution |
| `created_at` | string | ISO 8601 timestamp |

---

## GET /billing/activities

List all billing events: executions and credit purchases combined.

```
GET /billing/activities?limit=<n>&offset=<n>
```

### Query parameters

| Parameter | Default | Description |
|---|---|---|
| `limit` | 20 | Number of records to return |
| `offset` | 0 | Number of records to skip (for pagination) |

### Response fields (per record)

| Field | Type | Description |
|---|---|---|
| `type` | string | Activity type: `execution` or `credit_purchase` |
| `amount` | number | Credits consumed (executions) or added (purchases) |
| `created_at` | string | ISO 8601 timestamp |
| `details` | object | Type-specific details (execution ID, Stripe session, etc.) |
