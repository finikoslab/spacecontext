---
title: 'Webhook events and signatures'
sidebar_label: 'Webhooks'
description: 'Signed webhooks when a scan completes or fails or an automatic top-up is declined: the payload, HMAC-SHA256 checks in Node.js and Python, and retries.'
---

# Webhook events and signatures

Instead of polling, let Space Context call you. Add an endpoint in the [console](https://spacecontext.app/developers/console/) under **Webhooks**: an HTTPS URL, the events, and the mode (test events come from test keys, live events from live keys). The **signing secret** (`whsec_…`) is shown once.

## Events

| Event | When | `data` |
| --- | --- | --- |
| `scan.completed` | A scan finished | `{ "scan": Scan }` |
| `scan.failed` | A scan failed and was refunded | `{ "scan": Scan }` with `error` and `charge.refunded: true` |
| `wallet.auto_recharge_failed` | The bank declined an automatic top-up; it was turned off | `{ "reason", "amount_cents", "auto_recharge_enabled": false }` |

## Request

```http
POST /your/endpoint HTTP/1.1
Content-Type: application/json
User-Agent: SpaceContext-Webhooks/1
SpaceContext-Event-Id: evt_scn_8a…_completed
SpaceContext-Signature: t=1791200000,v1=5f2c…

{
  "id": "evt_scn_8a…_completed",
  "object": "event",
  "type": "scan.completed",
  "livemode": true,
  "created_at": "2026-10-05T10:15:03.000Z",
  "data": { "scan": { "object": "scan", "id": "scn_8a…", "space_id": "spc_3f…", "status": "complete", … } }
}
```

Answer with any `2xx` within 10 seconds. Do the work after answering.

## Walkthroughs of an organisation

When the scan is a walkthrough of an [organisation](../account/organisations.md), `scan.completed` and `scan.failed` carry one more object, `data.walkthrough`, beside `data.scan`. `data.scan` is unchanged. For every other scan `data.walkthrough` is absent: check that it is there before you read it.

The events go to the live endpoints of the organisation owner's account. This is the body of a `scan.completed` sent to an endpoint such as `https://example.com/webhooks/space-context`:

```json
{
  "id": "evt_scn_5c1e…_completed",
  "object": "event",
  "type": "scan.completed",
  "livemode": true,
  "created_at": "2026-12-15T09:16:03.000Z",
  "data": {
    "scan": { "object": "scan", "id": "scn_5c1e…", "space_id": "spc_7d20…", "status": "complete", … },
    "walkthrough": {
      "property_id": "spc_7d20…",
      "listing_id": "LIST-001",
      "counts": { "open_issues": 2, "issues_new": 1, "items_removed": 0, "items_not_seen": 3 },
      "compared_with": "scn_41b9…",
      "property_doubt": false,
      "needs_attention": true,
      "report": {
        "method": "POST",
        "path": "/v1/spaces/spc_7d20…/report/link",
        "body": { "kind": "checkout", "scan": "scn_5c1e…", "from": "scn_41b9…" }
      },
      "checklist": { "before": "confirmed", "after": "not_confirmed", "after_missing_required": 2 }
    }
  }
}
```

| Field | Type | Content |
| --- | --- | --- |
| `property_id` | string | The property: the id of the space, the same as `scan.space_id` |
| `listing_id` | string or `null` | The property's listing ID (the space's `external_id`) |
| `counts` | object or `null` | `null` on `scan.failed` |
| `counts.open_issues` | number or `null` | The open issues of this walkthrough |
| `counts.issues_new` | number or `null` | Issues the walkthrough before did not have |
| `counts.items_removed` | number or `null` | Items verified as removed, in physical items (two chairs are 2) |
| `counts.items_not_seen` | number or `null` | Items of the walkthrough before that this one did not show, in physical items. Not evidence of removal. |
| `compared_with` | string or `null` | The id of the walkthrough the counts compare this one with |
| `property_doubt` | boolean | `true` when most of what the two walkthroughs show differs: it may have been uploaded to the wrong property. See [Check the property](../account/organisations.md#check-the-property). |
| `needs_attention` | boolean | Always `true` on `scan.failed`. On `scan.completed`: `true` when `issues_new` or `items_removed` is above 0, or `property_doubt` is `true`. |
| `report` | object or `null` | How to get the report with your API key: `method` (`"POST"`), `path` and `body`. `null` on `scan.failed`. |
| `checklist` | object or `null` | What was confirmed of the walkthrough's [checklist](../account/organisations.md#checklists-before-and-after-a-walkthrough); `null` when it had none |
| `checklist.before`, `checklist.after` | string | `"none"`, `"confirmed"` or `"not_confirmed"` |
| `checklist.after_missing_required` | number | How many items the part after the video still needs while it is not confirmed; otherwise 0 |

- **Nothing to compare with.** `issues_new`, `items_removed` and `items_not_seen` are `null`, and `compared_with` is `null`, for the first walkthrough of a property, when one of the two walkthroughs has no full analysis, or when the comparison could not be read. `open_issues` is still given.
- **The report.** `report` describes a call to [`POST /spaces/{id}/report/link`](report.md#a-link-for-someone-with-no-account). Its `body` is `{ "kind": "checkout", "scan", "from" }` when there is a walkthrough to compare with, and `{ "kind": "inventory", "scan" }` otherwise. Nothing is built until you make the call.
- **The checklist.** `needs_attention` never depends on it. The part after the video can be confirmed up to 24 hours after the walkthrough was started, so it is often `"not_confirmed"` when the event is sent; the event is not sent again when it is confirmed.
- **On `scan.failed`:** `{ "property_id", "listing_id", "checklist", "counts": null, "compared_with": null, "property_doubt": false, "needs_attention": true, "report": null }`.
- If the walkthrough's data cannot be read when the event is built, the event is still sent, without `data.walkthrough`.

## Verify the signature

`SpaceContext-Signature` is `t=<unix seconds>,v1=<hex HMAC-SHA256>` of `"<t>.<raw body>"`, keyed with the whole signing secret (including `whsec_`). Verify it on the **raw** body, compare in constant time, and reject old timestamps:

```ts title="Node.js"
import { createHmac, timingSafeEqual } from 'node:crypto';

export function verifySpaceContext(rawBody: string, header: string, secret: string, toleranceSeconds = 300): boolean {
  const parts = Object.fromEntries(header.split(',').map((part) => part.split('=') as [string, string]));
  const timestamp = Number(parts.t);
  if (!Number.isInteger(timestamp) || Math.abs(Date.now() / 1000 - timestamp) > toleranceSeconds) return false;
  const expected = createHmac('sha256', secret).update(`${timestamp}.${rawBody}`).digest();
  const received = Buffer.from(parts.v1 ?? '', 'hex');
  return received.length === expected.length && timingSafeEqual(received, expected);
}
```

```python title="Python"
import hashlib, hmac, time

def verify_spacecontext(raw_body: bytes, header: str, secret: str, tolerance: int = 300) -> bool:
    parts = dict(part.split("=", 1) for part in header.split(","))
    try:
        timestamp = int(parts["t"])
    except (KeyError, ValueError):
        return False
    if abs(time.time() - timestamp) > tolerance:
        return False
    expected = hmac.new(secret.encode(), f"{timestamp}.".encode() + raw_body, hashlib.sha256).hexdigest()
    return hmac.compare_digest(expected, parts.get("v1", ""))
```

## Delivery

- **At least once.** An event can arrive more than once: use its `id` (also in `SpaceContext-Event-Id`) to ignore repeats. Ids are stable for the same fact: a scan completes once, so `evt_<scan>_completed` is sent once per endpoint even if the pipeline repeats a step.
- **Retries.** A failed delivery (no `2xx`, timeout, network error) is retried up to 8 times, waiting 30 seconds, then doubling up to an hour between attempts.
- **Auto-disable.** After 20 failed deliveries in a row the endpoint is turned off; turn it back on in the console.
- **Order** is not guaranteed.
- **Never redirected.** A `3xx` is a failure.

## Allowed URLs

`https` on port 443, with a public hostname: no IP addresses, no `localhost` or private names, no Space Context or Cloudflare hosts. The URL is checked when you add the endpoint and before every delivery. For local development, use a tunnel with a public HTTPS name.

## In the console

**Send test event** delivers a sample event (`data: { "test": true }`) and shows the answer. **Deliveries** lists recent attempts with their status and the last answer. Up to 10 endpoints per mode (10 for test events, 10 for live).

![Webhooks in the console: add an HTTPS endpoint for test or live events, choose scan.completed, scan.failed and wallet.auto_recharge_failed, and see your endpoints](/docs/console/webhooks.jpg)
