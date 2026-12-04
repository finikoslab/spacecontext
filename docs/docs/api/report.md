---
title: 'PDF reports: inventory and check-out'
sidebar_label: 'PDF reports'
description: 'Export a scan as an inventory and schedule of condition, or two scans as a check-out report of differences, as a PDF with signature lines, the original frames and their SHA-256 digests.'
---

# PDF reports: inventory and check-out

`GET /spaces/{id}/report` returns the **Report pack**: the space as the paper a landlord, a tenant, an agency or a claims handler expects, built from the same document as every other export, with the original frames each record cites.

```bash
curl "https://api.spacecontext.app/v1/spaces/spc_3f…/report?kind=inventory&language=en" \
  -H "Authorization: Bearer $SPACECONTEXT_API_KEY" -o inventory.pdf
```

The answer is `application/pdf` with a `Content-Disposition: attachment` header and a file name made from the space's name (`seaside-flat-inventory-2026-11-03.pdf`).

## Inventory and schedule of condition

`kind=inventory` (the default) lays one scan out:

- a cover with the property, the scan reference, when it was recorded and analysed, the recording length, how many records were confirmed on their frame by the photo check, and the SHA-256 of the source video when the client supplied one;
- how to read the report: the frames are original and unaltered, what "verified", "unconfirmed" and "not visual" mean, and that what is not listed was not filmed or not recognised, never proven absent;
- the areas at a glance, then the coverage notes: what the recording did not show;
- each area with its description, its items (one original frame, quantity, brand and model when read, location, condition and notes, photo check) and its issues (severity, suggested action, photo check);
- the key locations (meters, shut-offs, panels) and the facts stated in the walkthrough;
- a declaration with three signature lines (landlord or agent, tenant or guest, inventory clerk);
- an appendix with the time in the video and the SHA-256 of every frame reproduced: the same digest is obtained by hashing the frame served by the API.

`scan=scn_…` reports a past scan instead of the current one.

## Check-out report

`kind=checkout&from=scn_…` lays out the differences from the scan `from` (the check-in) to the scan `scan` (the current one when omitted), exactly as [`GET /spaces/{id}/diff`](./skills-and-diff.md#compare-two-scans) computes them:

- **Missing (confirmed)**: a frame of the check-out scan shows the place where the item was, without it;
- **Condition changed**, **New issues**, **Quantity changed**, **Moved**, **New items**, **Fixed (confirmed)**;
- **Not seen in the check-out recording**: present at check-in, not shown at check-out and not confirmed gone. The report says in so many words that this is not evidence of removal;
- the areas added, not filmed or changed.

Every difference carries a frame of each scan side by side, and the appendix lists the digests of both sets.

## Language

`language=en` (the default) or `language=it` chooses the report's own words: the English "Inventory and Schedule of Condition" and "Check-out Report", or the Italian "Verbale di consegna e inventario" and "Verbale di riconsegna". Text captured from the space (names, notes, what was said) stays as recorded, in whatever language the scan was made.

## What a key may read

The report is built from the document this key may read: a redacted document gives a redacted report, and the same 409 `ENRICHMENT_PENDING` applies to a key without `spaces:sensitive` while a space of the app is still being screened. For a space scanned with the app, a past scan (`scan` or `from`) requires the `spaces:sensitive` scope, as for the diff.

Whatever the scope, **sensitive values are withheld**, because a report changes hands:

- a Wi-Fi password or a door code recorded in the walkthrough appears as "sensitive value, not printed", and its value is removed from every other text;
- a sentence that names a credential (a password, a PIN, a door, gate or alarm code) is replaced whole by `[redacted]`, and the frames of that record are left out.

The check is automatic and reads the text, not the photographs. It does not find a code with no such word in its sentence ("press 7391, then the bell") or a value legible only in a frame: read a report before you hand it over.

## Frames

Each frame is embedded once, at most 60 per scan, read under the owner's own storage prefix with the same rules as the signed URLs of the document: for a space of the app, only the frames stored before the analysis the report is about. A frame that cannot be served is printed as "no frame". A report of a typical scan weighs 1–3 MB.

## A link for someone with no account

`POST /spaces/{id}/report/link` returns a URL that serves one report without a key, to hand to a tenant, a landlord or an agency:

```bash
curl -X POST https://api.spacecontext.app/v1/spaces/spc_…/report/link \
  -H "Authorization: Bearer $SPACECONTEXT_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"kind":"checkout","from":"scn_…","language":"en","expires_in":172800}'
```

```json
{ "url": "https://api.spacecontext.app/v1/report-links/…", "expires_at": "2026-12-05T10:00:00.000Z", "kind": "checkout", "language": "en", "filename": "….pdf" }
```

Every field of the body is optional: `kind`, `language`, `scan` and `from` mean what they mean above, and `expires_in` is the lifetime in seconds, from 300 to 604800 (7 days, the default). Only for spaces created through the API (`spc_…`).

Nothing is stored. The report is built again at each download, as a key without `spaces:sensitive` would read it, so a deleted space or scan ends the link. Otherwise a link cannot be withdrawn before it expires: keep `expires_in` as short as the handover needs. In the SDK: `client.spaces.reportLink(id, { kind, from, expiresIn })`. In the MCP server: [`get_report_link`](../mcp/tools.md#get_report_link).

In the console, the Export tab downloads the inventory in English or Italian, and the comparison of two scans in the History tab downloads the check-out report.
