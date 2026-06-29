# PollinPact Pro — REST API Reference
**v2.3.1** (internal build 2.3.1-hotfix-orchard-fees, last updated ~June 2026 probably)

> This doc covers the external-facing API. If you're looking for the internal broker dashboard endpoints, ask Renata — she has a separate Notion page that she refuses to merge here for reasons I stopped asking about after March.

Base URL: `https://api.pollinpact.pro/v2`

Auth header: `Authorization: Bearer <your_token>`

---

## Authentication

We use JWT bearer tokens. Get one by hitting `/auth/token` with your client credentials. Tokens expire after 8 hours. Refresh tokens last 30 days, unless Farhan's cron job has been running, in which case all bets are off (see known issue #441).

```
POST /auth/token
Content-Type: application/json

{
  "client_id": "your-client-id",
  "client_secret": "your-client-secret",
  "grant_type": "client_credentials"
}
```

Response:
```json
{
  "access_token": "eyJhbGci...",
  "expires_in": 28800,
  "token_type": "Bearer"
}
```

**Do not hardcode tokens in your integration.** (Yes I know we did this in the staging config. That's different. CR-2291 tracks cleaning that up.)

---

## Contracts

### `GET /contracts`

Returns a paginated list of pollination contracts visible to your account.

**Query params:**

| Param | Type | Default | Notes |
|---|---|---|---|
| `page` | int | 1 | |
| `per_page` | int | 25 | max 100, don't ask for more |
| `season` | string | current | e.g. `2026`, `2025` |
| `status` | string | all | `draft`, `active`, `completed`, `disputed` |
| `crop_type` | string | — | `almond`, `apple`, `cherry`, `blueberry`, `avocado` (avocado support is new, probably buggy, JIRA-8827) |
| `grower_region` | string | — | USDA region code or state abbrev |

**Example response:**

```json
{
  "data": [
    {
      "contract_id": "cntr_7x9bK2mR",
      "status": "active",
      "crop_type": "almond",
      "acreage": 340.5,
      "hive_count": 1362,
      "hive_density_per_acre": 4.0,
      "placement_date": "2026-02-12",
      "removal_date": "2026-03-08",
      "grower": {
        "id": "grwr_bQ8nL1",
        "name": "Vasquez Family Farms",
        "region": "CA-SJV"
      },
      "beekeeper": {
        "id": "bkpr_aM3kP9",
        "name": "Sunridge Apiary LLC"
      },
      "price_per_hive": 215.00,
      "total_value": 292830.00,
      "currency": "USD"
    }
  ],
  "meta": {
    "page": 1,
    "per_page": 25,
    "total": 142,
    "total_pages": 6
  }
}
```

---

### `GET /contracts/{contract_id}`

Single contract detail. Includes inspection records if any exist.

The `contract_id` format is always `cntr_` followed by 8 alphanumeric chars. If you're getting 404s on valid-looking IDs you might be hitting the v1 endpoint — check your base URL. Half the almond board integrations from last year had this problem.

**Response fields of note:**

- `strength_assessments` — array of hive strength checks done on placement/removal. Format documented under `/inspections` below.
- `dispute_flag` — boolean. If true, check `dispute_notes` before processing anything financial.
- `insurance_policy_ref` — string or null. Links to the insurer's policy number if the contract was underwritten. Useful for the Westfield integration. Ask me if this isn't populating, it depends on the insurer having their webhook configured (many don't).

---

### `POST /contracts`

Create a new draft contract.

```json
{
  "crop_type": "almond",
  "acreage": 200.0,
  "hive_count": 800,
  "placement_date": "2027-02-01",
  "removal_date": "2027-03-15",
  "grower_id": "grwr_bQ8nL1",
  "beekeeper_id": "bkpr_aM3kP9",
  "price_per_hive": 220.00,
  "payment_terms": "net30",
  "notes": "Late placement OK per verbal agreement — confirm in writing before status change"
}
```

Returns the created contract with `status: "draft"`. Nothing is binding until both parties confirm via `PATCH /contracts/{id}/confirm`. Don't skip that step. I'm serious. We had an incident in February.

**Required fields:** `crop_type`, `acreage`, `hive_count`, `placement_date`, `removal_date`, `grower_id`, `beekeeper_id`, `price_per_hive`

---

### `PATCH /contracts/{contract_id}`

Update a draft contract. Only works on `draft` status. Once confirmed you need to go through the amendment flow (documented below, eventually — TODO: write this).

---

### `PATCH /contracts/{contract_id}/confirm`

Marks the contract confirmed on behalf of the authenticated party. Requires confirmation from both grower and beekeeper before status flips to `active`. Each side hits this endpoint independently.

```json
{
  "confirmed_by_role": "grower",
  "signature_token": "tok_abc123xyz"
}
```

`signature_token` comes from the e-sign flow. If you're integrating a co-op portal and doing bulk confirmations, see the `/batch` endpoints — though fair warning those are v2.2 and haven't been load tested above ~30 contracts at a time. Stav said she'd fix this before cherry season. We'll see.

---

### `DELETE /contracts/{contract_id}`

Soft-deletes a draft. Does not work on active or completed contracts. Returns 409 with an error message if you try. The error message is in English even if the locale header is set to something else — known issue, not fixing before v3.

---

## Inspections

### `GET /inspections`

Query params: `contract_id`, `inspector_id`, `date_from`, `date_to`, `type` (`placement` | `removal` | `spot`)

Hive strength data lives here. The `frame_count` field is what most insurance adjusters care about — it's the average frames of bees per hive at time of inspection.

### `POST /inspections`

File a new inspection record against a contract. Only accessible to credentialed inspectors or integration partners with the `write:inspections` scope.

```json
{
  "contract_id": "cntr_7x9bK2mR",
  "inspection_type": "placement",
  "inspection_date": "2026-02-12",
  "inspector_id": "insp_gH7wK3",
  "hives_present": 1362,
  "avg_frame_count": 7.4,
  "avg_frame_count_threshold": 6.0,
  "notes": "Two hives with signs of nosema, flagged for follow-up",
  "gps_coords": {
    "lat": 36.7783,
    "lon": -119.4179
  }
}
```

The `avg_frame_count_threshold` — that 6.0 default is the California Almond Board standard for 2025-2026 season. It will be different for other crops and regions. Do not hardcode 6.0 in your client. Pull it from `GET /standards/{crop_type}/{region}/{season}` (see below, page doesn't exist yet, TODO before July).

---

## Payments

### `GET /payments`

List payment records. Filter by `contract_id`, `status` (`pending` | `paid` | `failed` | `refunded`), `date_from`.

### `POST /payments/initiate`

Trigger a payment for a completed contract. Requires `contracts:pay` scope. We run through Stripe on the backend — if a payment is failing and you're not getting a useful error code, it's probably a Stripe webhook timing thing. Ping me and I'll check the Stripe dashboard.

```json
{
  "contract_id": "cntr_7x9bK2mR",
  "amount": 292830.00,
  "currency": "USD",
  "payment_method_id": "pm_grwr_bQ8nL1_default",
  "memo": "2026 almond season — Vasquez Farms — final payment"
}
```

Note: partial payments aren't supported yet. It's been requested by three co-ops. It's on the roadmap. Q3 probably. Don't promise your clients it'll be sooner.

---

## Standards & Reference Data

### `GET /standards/{crop_type}/{region}/{season}`

Returns applicable hive density and quality standards for a given crop/region/season combination.

This endpoint was added in v2.3 and some of the data is still being populated by hand (Thibault is working through it). If you get a 204 with no body it means we don't have standards loaded for that combination yet. Do not treat 204 as an error — just fall back to showing the user a "contact your local extension office" message or something.

Supported `crop_type` values: `almond`, `apple`, `cherry`, `blueberry`, `avocado`, `cranberry` (cranberry is hardcoded placeholder values, do not use in production integrations — CR-2298)

---

## Webhooks

Register a webhook via the dashboard or `POST /webhooks`. We'll POST to your URL on the following events:

- `contract.confirmed` — both parties have confirmed
- `contract.activated` — placement date reached, status flipped
- `contract.completed` — removal date reached
- `contract.disputed`
- `inspection.filed`
- `payment.completed`
- `payment.failed`

Webhook payloads include a `X-Pollinpact-Signature` header — HMAC-SHA256 of the body using your webhook secret. Please verify this. I know it's annoying. The one co-op that doesn't verify it has been calling us every time someone sends them a test event from Postman.

Retry policy: we retry failed webhooks 5 times with exponential backoff over ~24 hours. After that the event is logged as dropped and you'll need to reconcile via polling.

---

## Error Codes

| Code | Meaning |
|---|---|
| 400 | Bad request — check the `errors` array in the response body |
| 401 | Invalid or expired token |
| 403 | Valid token but missing scope — check `required_scope` in response |
| 404 | Not found, or you don't have access to it (we don't distinguish, sorry) |
| 409 | State conflict — usually means you're trying to do something to a contract in the wrong status |
| 422 | Validation failed — `errors` array has field-level detail |
| 429 | Rate limited — 300 req/min per client, back off and retry |
| 500 | Our fault. It happens. Check status.pollinpact.pro |

---

## Rate Limits

300 requests per minute per `client_id`. Headers on every response:

```
X-RateLimit-Limit: 300
X-RateLimit-Remaining: 287
X-RateLimit-Reset: 1751234567
```

If you're building a sync that might spike — like the end-of-season batch reconciliation that the almond board runs — reach out before you run it and we can temporarily bump your limit. Don't just hit 429 a thousand times and wonder why your sync is broken. Someone did this in March. You know who you are.

---

## Changelog

**v2.3.1** (June 2026) — hotfix for orchard fee calculation rounding error that was off by $0.005 per hive compounded over large contracts. Sorry about that, Mireille caught it.

**v2.3** (April 2026) — added `/standards` endpoint, avocado crop type (beta), webhook retry logic, `insurance_policy_ref` field on contracts

**v2.2** (January 2026) — batch endpoints, improved error messages, cherry season prep

**v2.1** (October 2025) — inspection `spot` type, GPS coords on inspections, rate limit headers

**v2.0** (July 2025) — complete rewrite, don't ask about v1, it was bad

---

*Questions: api-support@pollinpact.pro or just text me honestly, the ticket queue is backed up*