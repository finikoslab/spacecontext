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
| **Owner**, **admin** | The people who manage the organisation. They manage properties, walkthroughs and checklists. Some organisation settings are for the owner only. |
| **Cleaner** | A member who sees only the properties assigned to them, the status and date of their walkthroughs, and the upload. A cleaner does not see comparisons, exports or who else uploaded. Where stays are recorded, today's turnovers, check-outs and check-ins come first. |
| **Upload link** | A link that lets a person with no account upload walkthroughs: for one property, or for one person and several properties. |

The properties are spaces of the owner's account. The owner's live [API keys](api-keys.md) read them subject to their scopes and billing access, and the owner's live [webhook](../api/webhooks.md#walkthroughs-of-an-organisation) endpoints receive their events.

## What a comparison says

A completed walkthrough is compared with the complete walkthrough recorded as its baseline when comparison processing began. If that baseline was deleted, moved away or excluded, the complete walkthrough before this walkthrough that still counts is used instead. The first walkthrough has nothing to compare with. Both walkthroughs need the full analysis (`level: "deep"`) for the organisation's comparison.

The comparison gives a verdict. The portfolio, property page, report, alerts and webhook use the same result. See the [full comparison contract](../api/skills-and-diff.md#compare-two-scans).

| Verdict | Means |
| --- | --- |
| `all_clear` | The check finished, every earlier area was filmed again, no change was confirmed, no earlier item was left unfound in a filmed area, and no record of this walkthrough was left unconfirmed by its photos. It does not mean there are no already known issues. |
| `nothing_new` | No change was confirmed and the check was whole, but an earlier item was not found in a filmed area or a record of this walkthrough was not confirmed by its photos. |
| `to_check` | There is a confirmed change. The headline names it. |
| `to_review` | There is something to look at, but no confirmed change. Each entry gives its reason. |
| `partly_checked` | No confirmed change or thing to review; an area filmed before was not filmed again, while the rest could be checked. |
| `incomplete` | The check could not run fully. This also covers a partial or failed photo check when there is no confirmed change, even if there are entries to review. |
| `other_property` | The walkthrough may be of another property. Nothing is compared until the property is checked. |
| `pending` | The comparison is being checked again. What is new is not yet known. |

For a comparison with a photo check, **new issues** need evidence that they are new. Something recorded for the first time is not automatically new. Damage with an unknown history belongs in `to_review`, with its reason. **Already known** issues and defects are listed apart: they are never counted as new and do not by themselves ask for attention.

**Items removed** need a photo of their place without them, and a photo check of the earlier item. **Not seen** means an earlier item was not found again without that proof. It may still be there. It is never called missing and never asks for attention by itself. A different count is `count_noted`: a note, not a confirmed change or a thing to review.

Removed and not-seen items are counted by quantity: a record with no quantity counts as one. The public comparison's `summary` counts entries instead. The organisation also counts things to review. Without a photo check on either walkthrough, rows and counts are only as recorded: none is confirmed, no alert is sent and the organisation report answers `409 INVALID_STATE`. The later walkthrough's `photo_check` says whether its photo check was `complete`, `partial`, `failed` or `off`; it can also be `null`. A partial or failed check is disclosed as a check that did not finish, never as an all-clear.

### Check the property

When the two walkthroughs share little, the comparison raises `property_doubt`. Both must have at least 8 item records, with more than half of the earlier records unmatched and more than half of the later records unmatched.

No changes are compared while the property is in doubt. Change lists and their counts are empty or zero. Coverage still says what each walkthrough filmed. Damage recorded in the later walkthrough can still be listed in `to_review`, with reason `property_doubt`; it is not called new. The doubt itself can cause an alert when the comparison has a photo check.

An owner or admin can confirm **this is the right property**, [move the walkthrough](#move-a-walkthrough-to-the-right-property), or [exclude it](#exclude-a-walkthrough-and-include-it-again). Confirmation makes it compare normally, with the usual evidence checks. Moving it clears that confirmation, even if it is later moved back.

Where organisation billing applies, an unconfirmed pair is not charged. The console report request returns a free warning PDF with `X-Report-Blocked-Reason: property_unconfirmed`. The public report route, report-link creation and opening a signed report link answer `409 INVALID_STATE` with `reason: property_unconfirmed`. No report usage is counted. See [Organisation billing](billing.md#organisation-billing).

### Removals could not be confirmed

A removal can be confirmed only when the later walkthrough was processed against the earlier one. Otherwise records are matched by content: `removals_unconfirmed` says that zero confirmed removals does not prove nothing was removed. Unmatched items stay not seen. New issues still need their own evidence against this baseline.

Moving, excluding or including can start a fresh check against the effective baseline. While it runs, the comparison is `pending`; no report of that pair is built or charged. When it ends, the comparison and any alert are decided again.

### Alert emails

An alert is due when a comparison with a photo check asks for attention: a confirmed new issue, a confirmed removal, a worse condition, something in `to_review`, or doubt about the property. No alert is sent while the comparison is being checked. A first walkthrough, a pair without full analysis, and a pair without a photo check send none. Items not seen, already known issues, changed counts, new items and moved items alone do not cause an alert. An incomplete check alone does not either.

The email lists up to 10 findings. Things to review are listed separately and are never called new. The immediate email does not include their reason codes; the comparison and report do. An alert is recorded per walkthrough and baseline pair: retries, moves and corrections do not send a pair already recorded as sent again. This is not an absolute delivery guarantee: a crash after sending but before recording success can cause a repeat.

Alerts are on by default. The owner can switch alerts off with `alerts_enabled` and choose recipients with `alert_member_ids`: active owners and admins only, plus `alert_email` when set. With nobody chosen, only `alert_email` receives them if set; otherwise the owner and all active admins do. If every chosen member has left and there is no alert address, the owner and active admins receive them. Cleaners never do. Switching alerts on does not send old alerts retrospectively.

The owner sets the organisation's language, English (`en`) or Italian (`it`). English is the default. Alert wording uses that language. Finding titles stay as recorded.

### Evening summary email

The summary covers today's walkthroughs and properties with a check-out expected today. It uses the latest walkthrough of the day that counts for each property. No email is sent when there is neither a walkthrough nor an expected check-out.

It is scheduled at 18:00 in the organisation's timezone. A missed send can be caught up through 21:59. It goes to the alert recipients in the organisation's language, with separate sections: **To look at**, **Partly checked**, **No change confirmed**, **All clear** and **Could not be checked**. The last section gives the reason, such as no upload, an unreadable video, a first walkthrough, work still in progress or another property. Review entries shown in the summary keep their reasons; items not seen are never counted as missing.

It is on by default during the free comparison and pilot, and for organisations exempt from billing. It is off by default on a subscription. An owner or admin can set `daily_summary.enabled` to `true` or `false`, or `null` to follow the billing default. This is separate from the immediate alert switch. It is never sent after billing access has ended, even if enabled. A pilot that has expired does not return to the free-comparison default.

## Move a walkthrough to the right property

An owner or an admin can move a walkthrough to another property of the same organisation. Only a complete or a failed walkthrough can be moved.

- The walkthrough goes to the target property with its report and its video. It takes its place there by its own completion time.
- Its count in the month's usage moves to the target property. The organisation's total does not change.
- The walkthrough keeps where it came from, when it was moved and who moved it. Owners and admins see this.
- When the walkthrough is complete, both properties are compared again, with a fresh check against their effective baselines where possible. See [Removals could not be confirmed](#removals-could-not-be-confirmed).
- On the source property, a walkthrough that was compared with the moved one is now compared with the one before it.
- **Alerts:** a changed comparison on either property can cause an alert under the rules above. The moved walkthrough itself is considered for an alert on the target only if it is now the latest there. A pair already recorded as sent is not sent again.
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

Including it again undoes all of this: it counts again, and the walkthrough after it is compared with it again. The property's comparison is computed again each time. Either action can cause an alert for the latest comparison after its check ends. A pair already recorded as sent is not sent again.

## Portfolio: search, filters and counters

The manager's portfolio lists properties by name. A cleaner's list holds assigned properties; where stays are recorded, today's turnovers, check-outs and check-ins come first.

**Search** matches part of the name or of the listing ID, in any capitals, up to 100 characters.

**Filters:**

| Filter | Lists the properties |
| --- | --- |
| `attention` | whose latest comparison has `attention: true`, or whose latest walkthrough that is neither cancelled nor excluded failed |
| `failed` | whose latest walkthrough failed |
| `no_walkthrough` | with no walkthrough yet |
| `doubt` | whose latest comparison carries the [warning](#check-the-property) |
| `pending` | that have two walkthroughs to compare and no current stored comparison yet |
| `awaiting` | whose expected check-out has passed with no walkthrough since; only where stays are recorded, for owners and admins |
| `reading` | whose latest walkthrough is queued or being read, or, for owners and admins, has its comparison not there yet: nothing to do but wait. The console's **Being read now** |

Each filter has a counter: how many properties it lists within the current search, next to the count of all of them. The three filters about the comparison (`attention`, `doubt`, `pending`) and their counters are for owners and admins.

**Counters** for owners and admins:

- per property: the open issues of its latest complete walkthrough that counts, the walkthroughs and the reports of this month, and the latest comparison's new issues, items removed, not seen, things to review, verdict and attention flag; reports included in the pilot or free comparison are not counted as charged reports;
- for the organisation: the walkthroughs started this week, from Monday 00:00 UTC.

A failed or cancelled walkthrough is not counted in the week or the month.

With `limit`, the list comes in pages of up to 200 properties and includes the filter counters. Without it, the API returns the whole matching list, up to 1 000 properties. A missing or outdated stored comparison makes `comparison_pending` true. A stored comparison can also have verdict `pending` while its evidence is checked again.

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
| `needs_attention` | `yes` when the walkthrough failed or its stored comparison has `attention: true`. Always `no` for an excluded walkthrough. |
| `excluded` | `yes` or `no` |
| `moved_from_property_id` | The property it was moved from, if it was moved |
| `report_endpoint` | For a complete walkthrough, the console request that builds its report. It is not a link: a report is built when asked for. |
| `checklist_before`, `checklist_after` | `none`, `confirmed` or `not_confirmed` |
| `checklist_after_missing_required` | How many items the checklist after the video still needs, while it is not confirmed; otherwise 0 |
| `to_review` | How many things the comparison leaves to review; empty without a stored comparison for this walkthrough |
| `verdict` | The comparison verdict; empty without a stored comparison for this walkthrough |

Times are ISO 8601 in UTC.

The JSON export is `{ "data": [...], "truncated": false }`. Each entry has the same facts with these names: `id`, `property` (`id`, `name`, `external_id`), `status`, `error_code`, `uploaded_at`, `completed_at`, `uploaded_by`, `uploaded_with` (`link_id`, `label`, or `null`), `open_issues`, `comparison` (`from_scan_id`, `issues_new`, `items_removed`, `not_seen`, `property_doubt`, `to_review`, `verdict`, `attention`, and `removals_unconfirmed: true` when it applies; or `null`), `needs_attention`, `excluded_at`, `moved_from_property_id`, `report` and `checklist` (`before`, `after`, `after_missing_required`).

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
| `error` | No name; no listing ID; a listing ID with spaces or accented characters; the same listing ID earlier in the file; the organisation at its property limit (at most 1 000, lower during a pilot); or a listing ID already used by a space of the owner's account outside the organisation |

An error on one line never stops the other lines. Sending the same file twice changes nothing the second time, and a corrected file applies only the corrections.

**Size.** A file has at most 2 000 properties and 524 288 characters. One import writes at most 500 properties: the answer counts the rest as `pending`, and sending the same file again continues from there until `pending` is 0.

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

Owners and admins see it on the walkthrough; a cleaner sees it on the walkthroughs they uploaded. The walkthrough report has a "Checklist" section with both parts, each item ticked or not, and when it was confirmed. Confirmation labels containing an email address are omitted from the report. The [walkthrough export](#export-walkthroughs) and the [webhook](../api/webhooks.md#walkthroughs-of-an-organisation) carry a summary: `none`, `confirmed` or `not_confirmed` for each part.
