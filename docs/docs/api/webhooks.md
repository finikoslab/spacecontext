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
| `scan.failed` | A scan failed | `{ "scan": Scan }` with `error`; `charge.refunded` says whether its charge was refunded |
| `wallet.auto_recharge_failed` | The bank declined an automatic top-up; it was turned off | `{ "reason", "amount_cents", "auto_recharge_enabled": false }` |

## Request

Requests have `Content-Type: application/json`, `User-Agent: SpaceContext-Webhooks/1`, `SpaceContext-Event-Id` and `SpaceContext-Signature` headers. The signature header is `t=<unix seconds>,v1=<hex HMAC-SHA256>`.

The JSON envelope has `id`, `object: "event"`, `type`, `livemode`, `created_at` (an ISO timestamp) and `data`. A scan event puts the scan in `data.scan`.

Answer with any `2xx` within 10 seconds. Do the work after answering.

## Walkthroughs of an organisation

When the scan is a walkthrough of an [organisation](../account/organisations.md), `scan.completed` and `scan.failed` carry one more object, `data.walkthrough`, beside `data.scan`. `data.scan` is unchanged. For every other scan `data.walkthrough` is absent: check that it is there before you read it.

The events go to the live endpoints of the organisation owner's account. `data.walkthrough` has these fields:

| Field | Type | Content |
| --- | --- | --- |
| `property_id` | string | The property id, the same as `scan.space_id` |
| `listing_id` | string or `null` | The space's `external_id` |
| `counts` | object or `null` | `null` on `scan.failed` |
| `counts.open_issues` | number or `null` | Open issues of this walkthrough |
| `counts.issues_new` | number or `null` | Entries in `issues.new`; confirmed new with a photo-checked comparison |
| `counts.items_removed` | number or `null` | Entries in `items.removed`, summed by quantity; confirmed with a photo-checked comparison |
| `counts.items_not_seen` | number or `null` | Earlier items not found again without proof of removal, summed by quantity. Never missing. |
| `counts.items_worse` | number or `null` | Entries in the comparison's `items.condition_changed` |
| `counts.to_review` | number or `null` | Total things to review, never a count of new issues |
| `verdict` | string or `null` | `all_clear`, `nothing_new`, `partly_checked`, `incomplete`, `to_review`, `to_check`, `other_property` or `pending` |
| `verdict_reason` | string or `null` | For `incomplete` or `partly_checked`: `no_photo_check`, `check_unavailable`, `removals_unconfirmed` or `area_not_filmed`; otherwise `null` |
| `check_state` | string or `null` | `pending` while the comparison is being checked again; otherwise `done`. `null` without a comparison. |
| `to_review` | array | Up to 10 entries, each with `kind`, `label`, `area` and `reason`. `counts.to_review` gives the total. |
| `compared_with` | string or `null` | The baseline walkthrough id |
| `property_doubt` | boolean | The pair may show different properties. Nothing is compared until checked. |
| `needs_attention` | boolean | `true` on failure; otherwise the comparison's `outcome.attention` |
| `report` | object or `null` | A request description: `method` (`POST`), `path`, `body`. `null` on failure or while blocked by property doubt. |
| `report_blocked_reason` | string, optional | `property_unconfirmed` when the unconfirmed pair's public report is blocked under organisation billing. Otherwise absent. |
| `checklist` | object or `null` | Summary of the [checklist](../account/organisations.md#checklists-before-and-after-a-walkthrough); `null` when it had none |
| `checklist.before`, `checklist.after` | string | `none`, `confirmed` or `not_confirmed` |
| `checklist.after_missing_required` | number | Required items still unticked while the after part is unconfirmed; otherwise zero |

- **Nothing to compare with.** Comparison counts, `compared_with`, `verdict`, `verdict_reason` and `check_state` are `null` for a first walkthrough, a pair without full analysis or a comparison that cannot be read. `to_review` is empty, `property_doubt` and `needs_attention` are false. `open_issues` is still supplied when known.
- **Attention.** With a photo-checked comparison, property doubt asks for attention. Otherwise the check must be finished and have a confirmed new issue, removal, worse condition or something to review. Known issues, items not seen, changed counts, new or moved items and an incomplete check alone do not set it. See [Verdict and attention](skills-and-diff.md#verdict-and-attention).
- **No photo check.** With `basis: "unchecked"` in the comparison, the counts are as recorded, none is confirmed and `needs_attention` is false.
- **Another property.** Change counts are zero and `verdict` is `other_property`. Damage recorded now can still be in `to_review` with reason `property_doubt`, never called new. While the public report is blocked, `report` is `null` and `report_blocked_reason` is present. Confirmation does not send another event.
- **The report.** When supplied, it describes [`POST /spaces/{id}/report/link`](report.md#a-link-for-someone-with-no-account), at `/v1/spaces/{property_id}/report/link`. Its `body` has `kind: "checkout"`, `scan` and `from` when compared, or `kind: "inventory"` and `scan` otherwise. This is a request description, not a signed link. Report access and charge rules apply when called. A pair still being checked can answer `409 INVALID_STATE`.
- **The checklist.** It never sets `needs_attention`. The after part can be confirmed up to 24 hours after declaration. This does not send another event.
- **On failure.** `counts`, `compared_with`, `verdict`, `verdict_reason`, `check_state` and `report` are `null`; `property_doubt` is false, `to_review` is empty, `needs_attention` is true. Property identity and the checklist summary remain.
- If the walkthrough's property data cannot be read when the event is built, the event is still sent without `data.walkthrough`. If only its comparison cannot be read, the walkthrough object remains, without comparison results.

## Verify the signature

`SpaceContext-Signature` is `t=<unix seconds>,v1=<hex HMAC-SHA256>` of `"<t>.<raw body>"`, keyed with the whole signing secret (including `whsec_`). Verify it on the **raw** body, compare in constant time, and reject timestamps outside your chosen tolerance (in seconds):

```ts title="Node.js"
import { createHmac, timingSafeEqual } from 'node:crypto';

export function verifySpaceContext(rawBody: string, header: string, secret: string, toleranceSeconds: number): boolean {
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

def verify_spacecontext(raw_body: bytes, header: str, secret: str, tolerance: int) -> bool:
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

- **At least once.** An event can arrive more than once: use its `id` (also in `SpaceContext-Event-Id`) to ignore repeats. Ids are stable for the same fact: a scan completes once, so `evt_<scan>_completed` creates only one delivery record per endpoint even if the pipeline repeats a step. Delivery retries can still repeat the request.
- **Retries.** A failed delivery (no `2xx`, timeout, network error) is attempted up to 8 times in total, waiting 30 seconds, then doubling up to an hour between attempts. If the delivery queue is unavailable, the fallback makes one attempt without retries.
- **Auto-disable.** After 20 failed delivery attempts in a row the endpoint is turned off; turn it back on in the console.
- **Order** is not guaranteed.
- **Never redirected.** A `3xx` is a failure.

## Allowed URLs

`https` on port 443, with a public hostname: no IP addresses, no `localhost` or private names, no Space Context or Cloudflare hosts. The URL is checked when you add the endpoint and before every delivery. For local development, use a tunnel with a public HTTPS name.

## In the console

**Send test event** delivers a sample event (`data: { "test": true }`) and shows the answer. **Deliveries** lists recent attempts with their status and the last answer. Up to 10 endpoints per mode (10 for test events, 10 for live).

![Webhooks in the console: add an HTTPS endpoint for test or live events, choose scan.completed, scan.failed and wallet.auto_recharge_failed, and see your endpoints](/docs/console/webhooks.jpg)
