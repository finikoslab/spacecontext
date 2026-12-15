---
title: 'Organisations: properties, walkthroughs and checklists'
sidebar_label: 'Organisations'
description: 'What an organisation does in Space Context: comparisons between walkthroughs, moving or excluding a walkthrough, portfolio search and filters, exports, property import and checklists.'
---

# Organisations: properties, walkthroughs and checklists

An **organisation** is a shared workspace for a team that looks after many properties. This page says what it does with walkthroughs: what a comparison reports, how to correct a walkthrough that is in the wrong place, how to search the portfolio, what the exports contain, how to import properties, and how checklists work.

An account can open an organisation only after Space Context has enabled it for that account.

## Words used here

| Word | Means |
| --- | --- |
| **Property** | A space of the organisation, with a **listing ID**: your own reference, stored as the space's `external_id`. An organisation has at most 1 000 properties. |
| **Walkthrough** | A scan of a property: one video. |
| **Owner**, **admin** | The people who manage the organisation. They see everything on this page. |
| **Cleaner** | A member who sees only the properties assigned to them, the status and date of their walkthroughs, and the upload. A cleaner does not see comparisons, exports or who else uploaded. |
| **Upload link** | A link that lets a person with no account upload walkthroughs: for one property, or for one person and several properties. |

The properties are spaces of the owner's account. The owner's live [API keys](api-keys.md) read them like any other space, and the owner's live [webhook](../api/webhooks.md#walkthroughs-of-an-organisation) endpoints receive their events.

## What a comparison says

When a walkthrough completes, it is compared with the complete walkthrough before it on the same property (an [excluded](#exclude-a-walkthrough-and-include-it-again) one is skipped). The first walkthrough of a property has nothing to compare with. Both walkthroughs need the full analysis (`level: "deep"`); otherwise no comparison is shown and no alert is sent.

| | Means |
| --- | --- |
| **New issues** | Issues of this walkthrough that the one before did not have. Each has its title and, when known, its area. |
| **Items removed** | **Verified only.** A frame of this walkthrough shows the place where the item was, without it, and the earlier record of that item had itself been verified on a photo. |
| **Not seen** | Items of the walkthrough before that this one did not show, and that are not verified as removed. They may be gone, or their place was not filmed. This is a count. It is never called missing. |

Items are counted as physical items, by quantity: two chairs verified as gone are 2 removed, and one record "Glass ×6" not shown is 6 not seen. A record with no quantity counts as one. The public comparison ([`GET /spaces/{id}/diff`](../api/skills-and-diff.md#compare-two-scans)) is unchanged and counts entries.

The same numbers are used everywhere: the portfolio, the property, the walkthrough report, the alert email, the exports and the webhook.

### Check the property

A walkthrough uploaded to the wrong property shares little with the one before it. When that happens the comparison carries a warning (`property_doubt`):

> Most of what this walkthrough shows differs from the previous one. If it was uploaded to the wrong property, upload it to the right one and do not rely on this comparison.

The warning appears when both walkthroughs have at least 8 item records, more than half of the earlier records have no counterpart in the later one, and more than half of the later records are new. It changes no count and no list: the comparison is shown as computed, with the warning before it. The walkthrough report prints the same line before its verdict, and an alert email starts with it. The warning alone sends no alert.

If the walkthrough is of another property, [move it](#move-a-walkthrough-to-the-right-property). If it should not count at all, [exclude it](#exclude-a-walkthrough-and-include-it-again).

### Removals could not be confirmed

A removal can be verified only when the later walkthrough was analysed against the earlier one. After a walkthrough is moved, or when the walkthrough it was analysed against no longer counts (excluded, moved away or deleted), the two walkthroughs are matched by content instead. Then:

- no removal can be verified, so the count of items removed is 0;
- the comparison says "removals could not be confirmed" (`removals_unconfirmed`), not "nothing removed";
- an item with no counterpart is counted as not seen;
- new issues are reported as usual.

The walkthrough report says the same in its verdict ("Removed items could not be confirmed"), and so does an alert email about such a comparison.

### Alert emails

An alert email goes to the organisation's alert address, or to the owner when none is set. It is sent when a walkthrough completes, only when the comparison has a new issue or a verified removal. A first walkthrough, a walkthrough with nothing new, and a pair that cannot be compared send nothing. Items not seen never cause an alert. The email lists up to 10 titles.

## Move a walkthrough to the right property

An owner or an admin can move a walkthrough to another property of the same organisation. Only a complete or a failed walkthrough can be moved.

- The walkthrough goes to the target property with its report and its video. It takes its place there by its own completion time.
- Its count in the month's usage moves to the target property. The organisation's total does not change.
- The walkthrough keeps where it came from, when it was moved and who moved it. Owners and admins see this.
- When the walkthrough is complete, both properties are compared again at once, by content, with no new analysis. See [Removals could not be confirmed](#removals-could-not-be-confirmed).
- On the source property, a walkthrough that was compared with the moved one is now compared with the one before it.
- **Alerts:** nothing is sent about the source property. One alert is sent about the target property only when the moved walkthrough is complete, is now the latest there, and has a new issue against the one before it.
- The owner's API key finds the scan under the target space from then on. For a complete walkthrough, search is updated for both spaces.
- Its checklist does not change: what was asked and confirmed stays as it was.

Moving a walkthrough to the property it is already on changes nothing and sends nothing.

## Exclude a walkthrough, and include it again

An owner or an admin can exclude a complete walkthrough from comparisons, and include it again later.

An excluded walkthrough:

- stays in the property's list of walkthroughs, marked as excluded, with when and by whom (for owners and admins);
- is still shown as the property's latest upload when it is the latest;
- no longer counts as the latest walkthrough for open issues, the comparison or the thumbnail: the property goes back to the latest walkthrough that counts;
- is not compared with anything: a later walkthrough is compared with the one before the excluded one;
- sends no alert, and never "needs attention" in the exports;
- is still served by the public API, and still counts in the month's usage.

Including it again undoes all of this: it counts again, and the walkthrough after it is compared with it again. The property's comparison is computed again each time. Excluding and including send no alert, and doing either twice changes nothing.

## Portfolio: search, filters and counters

The portfolio lists the properties by name. A cleaner's list holds only the assigned properties.

**Search** matches part of the name or of the listing ID, in any capitals, up to 100 characters.

**Filters:**

| Filter | Lists the properties |
| --- | --- |
| `attention` | whose latest comparison has a new issue or a verified removal |
| `failed` | whose latest walkthrough failed |
| `no_walkthrough` | with no walkthrough yet |
| `doubt` | whose latest comparison carries the [warning](#check-the-property) |
| `pending` | that have two walkthroughs to compare and whose comparison is still being computed |

Each filter has a counter: how many properties it lists within the current search, next to the count of all of them. The three filters about the comparison (`attention`, `doubt`, `pending`) and their counters are for owners and admins.

**Counters** for owners and admins:

- per property: the open issues of its latest complete walkthrough that counts, the walkthroughs and the reports of this month, and the latest comparison as three numbers (new issues, items removed, not seen);
- for the organisation: the walkthroughs started this week, from Monday 00:00 UTC.

A failed or cancelled walkthrough is not counted in the week or the month.

The list comes in pages of up to 200 properties. The comparison is normally kept when a walkthrough completes; a property is `pending` only while its comparison is being computed again.

## Export walkthroughs

Owners and admins can export the organisation's walkthroughs as CSV or JSON. A cleaner cannot: the export names who uploaded.

The export can be narrowed by the date the walkthrough was started (a day such as `2026-12-15`, read as the whole day in UTC, or an ISO time), by property, by status, and to the walkthroughs that need attention. It lists the newest first, at most 5 000 in one file; when there are more the file says so (`truncated: true` in JSON, the header `X-Truncated: true` with the CSV): narrow the dates. Cancelled uploads are left out.

The CSV columns, in this order:

| Column | Content |
| --- | --- |
| `property` | The property's name |
| `listing_id` | Its listing ID |
| `walkthrough_id` | The scan id (`scn_…`) |
| `uploaded_at` | When the video was sent; for a walkthrough still waiting for its video, when it was started |
| `uploaded_by` | The member's email, `upload link`, or `upload link: <label>` for a person's link |
| `status` | `awaiting_upload`, `queued`, `processing`, `complete` or `failed` |
| `error` | The error code of a failed walkthrough |
| `completed_at` | When the analysis completed |
| `open_issues` | Open issues of a complete walkthrough |
| `new_issues`, `items_removed`, `items_not_seen` | The comparison. Filled only for the walkthrough the property's current comparison is of (its latest complete one that counts). Earlier walkthroughs have these empty: their numbers are in their report. |
| `property_doubt` | `yes` or `no` when there is a comparison: the [warning](#check-the-property) |
| `needs_attention` | `yes` when the walkthrough failed, or its comparison has a new issue, a verified removal or the warning. Always `no` for an excluded walkthrough. |
| `excluded` | `yes` or `no` |
| `moved_from_property_id` | The property it was moved from, if it was moved |
| `report_endpoint` | For a complete walkthrough, the console request that builds its report. It is not a link: a report is built when asked for. |
| `checklist_before`, `checklist_after` | `none`, `confirmed` or `not_confirmed` |
| `checklist_after_missing_required` | How many items the checklist after the video still needs, while it is not confirmed; otherwise 0 |

Times are ISO 8601 in UTC. A row looks like this (the header is the list above):

```csv
Quay Flat 4,LIST-001,scn_5c1e…,2026-12-15T09:12:40.000Z,ana@example.com,complete,,2026-12-15T09:16:02.000Z,2,1,0,3,no,yes,no,,…,confirmed,not_confirmed,2
```

The JSON export is `{ "data": [...], "truncated": false }`. Each entry has the same facts with these names: `id`, `property` (`id`, `name`, `external_id`), `status`, `error_code`, `uploaded_at`, `completed_at`, `uploaded_by`, `uploaded_with` (`link_id`, `label`, or `null`), `open_issues`, `comparison` (`from_scan_id`, `issues_new`, `items_removed`, `not_seen`, `property_doubt`, and `removals_unconfirmed: true` when it applies; or `null`), `needs_attention`, `excluded_at`, `moved_from_property_id`, `report` and `checklist` (`before`, `after`, `after_missing_required`).

Both CSV files on this page are UTF-8 with a byte order mark, lines ending CRLF, quoted as in RFC 4180. A cell that a spreadsheet would run as a formula (one that starts with `=`, `+`, `-`, `@`, a tab or a carriage return) is written with an apostrophe in front, so it is shown as text.

## Export upload links

Owners and admins can export the upload link of every property as CSV, with these columns:

| Column | Content |
| --- | --- |
| `listing_id` | The property's listing ID |
| `name` | The property's name |
| `upload_link` | The link, only when this very export created it; otherwise empty |
| `status` | `active`, `expired`, `none` (the property has no link) or `created` (made by this export) |
| `expires_at` | When the link stops working |
| `last_used_at` | When it was last used |

**An existing link cannot be exported.** A link's secret is shown once, when the link is made; only its SHA-256 hash is stored. So a plain export shows which properties have a link that works and until when, with the `upload_link` column empty, and creates nothing.

The export can instead **create the missing links**: one for every property that has no link that works (none, or an expired one). Those rows have the status `created` and the link itself, this once. A property whose link works is left alone, with the column empty. Asking again creates nothing and shows no link again, so save the file. New links work for 90 days unless you choose another length, from 1 to 365 days.

A link that works is never replaced in bulk, because replacing it stops the link people already hold. Replace it one property at a time: the new link is shown once and the old one stops.

The export covers the links of single properties, not the links made for one person.

## Import properties from a CSV

Owners and admins can add many properties at once from a CSV: one property per line, its name and its listing ID.

**Preview first.** The import can run as a preview that writes nothing and answers exactly what the real import would: for every line, `create`, `update`, `skip` or `error`, with the reason.

**Columns.** Without a header line, the first column is the name and the second is the listing ID. With a header line that names both columns, they may come in either order. Capitals do not matter. Accepted header names:

| Column | Header |
| --- | --- |
| Name | `name`, `property`, `property name`, `nome`, `nome struttura` |
| Listing ID | `listing id`, `listing_id`, `listing`, `external_id`, `external id`, `id`, `id annuncio`, `codice` |

**A header that cannot be read.** If the first line has one of these words but does not name both columns (for example `name, address`), nothing in the file is written. Every line is an error, and the first one says to name the columns `name` and `listing ID`. Fix the header and send the file again.

**Format.** Fields are separated by commas, semicolons or tabs; the separator is read from the first line. Quoted fields may hold separators and line breaks. Blank lines are skipped.

**What each line does.** Lines are matched on the listing ID, in any capitals:

| Result | When |
| --- | --- |
| `create` | The organisation has no property with this listing ID |
| `update` | It has one, with another name: the property is renamed |
| `skip` | It has one, with this name |
| `error` | No name; no listing ID; a listing ID with spaces or accented characters; the same listing ID earlier in the file; the organisation already at 1 000 properties; or a listing ID already used by a space of the owner's account outside the organisation |

An error on one line never stops the other lines. Sending the same file twice changes nothing the second time, and a corrected file applies only the corrections.

**Size.** A file has at most 2 000 properties and about 512 KB. One import writes at most 500 properties: the answer counts the rest as `pending`, and sending the same file again continues from there until `pending` is 0.

## Checklists before and after a walkthrough

A checklist is what the person filming is told and asked to confirm. It has two parts, each optional: one **before** the video and one **after** it. Each part is a message, a list of items to tick, or both.

### Where a checklist is set

- The **organisation** has a default checklist.
- Each **property** uses the default, has its own checklist, or has checklists **off**.

Owners and admins set them, for one property or for several at once (chosen one by one, by a search on the name or listing ID, or all). A part with no message and no item is no checklist.

### The four modes

Each part has a mode that says what confirming it needs:

| Mode | To confirm |
| --- | --- |
| All (`all`) | Tick every item |
| At least one (`any`) | Tick at least one item |
| Required items (`required`) | Tick every item marked as required; the others are optional |
| Acknowledge only (`acknowledge`) | Nothing to tick: confirming means "I have read this" |

Without a choice, a part with items is `all` and a part with only a message is `acknowledge`. `any` needs at least one item, and `required` needs at least one item marked as required.

### Limits

| | Limit |
| --- | --- |
| Message | 600 characters |
| Items per part | 15 |
| Item text | 140 characters |

### What the cleaner sees

The same applies to a member who uploads from the console and to a person who uploads with an upload link.

- **Before the video.** The person gets the message and the items of the property and confirms them. The upload does not start without the confirmation the mode asks for. If the checklist was changed in the meantime, the upload is refused with the checklist as it is now, to be confirmed again.
- **After the video.** Once the video is sent, the person confirms the second part. This one is never required: the upload, the analysis and the alerts do not wait for it, and it never makes a walkthrough "need attention". It can be confirmed, and confirmed again (the last one counts), for 24 hours after the walkthrough was started. If it never arrives, it reads "not confirmed".

A property with no checklist asks nothing.

### What is kept with the walkthrough

Each walkthrough keeps its own copy of the checklist as it was when the walkthrough was started: the message, the mode, every item and whether it was ticked, whether each part was confirmed, when, and by whom (the member's email, `upload link`, or `upload link: <label>` for a person's link).

Changing the checklist later, turning it off, or moving the walkthrough to another property does not change this copy.

Owners and admins see it on the walkthrough; a cleaner sees it on the walkthroughs they uploaded. The walkthrough report has a "Checklist" section with both parts, each item ticked or not, and who confirmed and when. The [walkthrough export](#export-walkthroughs) and the [webhook](../api/webhooks.md#walkthroughs-of-an-organisation) carry a summary: `none`, `confirmed` or `not_confirmed` for each part.
