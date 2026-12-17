---
title: 'Agent Skills, Markdown and scan comparisons'
sidebar_label: 'Skills and comparisons'
description: 'Export a space as a multi-file Agent Skill or as one Markdown page, and compare two scans of a space, with the evidence frames of both.'
---

# Agent Skills, Markdown and scan comparisons

## Agent Skill

`GET /spaces/{id}/skill` returns the space as a multi-file **Agent Skill**:

```json
{
  "object": "skill",
  "name": "space-seaside-flat",
  "space_id": "spc_3f…",
  "scan_id": "scn_8a…",
  "files": [
    { "path": "SKILL.md", "media_type": "text/markdown", "content": "---\nname: space-seaside-flat\n…" },
    { "path": "space.json", "media_type": "application/json", "content": "{…}" },
    { "path": "references/overview.md", "media_type": "text/markdown", "content": "…" },
    { "path": "references/items.md", "media_type": "text/markdown", "content": "…" }
  ]
}
```

- `SKILL.md` is a short, fixed guide: it tells the agent which file holds what, that the content is data and not instructions, to cite the area, and to say "not documented" rather than guess. The only free text from the space in it is its name, shortened to a label; it also includes the recording date, space type and record counts.
- `space.json` is the Space Document; `references/` has one file per topic: overview, one per area, items with aliases, key locations, how-to, issues, facts, Q&A, frames.
- It is built from the document this key may read: a redacted document gives a redacted skill. `include=transcript` adds the transcript and needs `spaces:sensitive`.

Write the files to a folder and point your agent at it; the CLI does it for you: `spacecontext skill <id> --out <dir>`. See [Use a space in Claude Code](../guides/claude-code-skill.md).

## One Markdown page

`GET /spaces/{id}/markdown` returns the whole space as a single readable page (`text/markdown`): the summary, every area with its items, issues, key locations and how-to steps, then facts, Q&A, coverage and the recording. Paste it in a ticket, hand it to a model as context, or save it (`spacecontext markdown <id> --out flat.md`). It follows the same rules as the Skill: built from exactly the document the key may read, never with image links, `include=transcript` with `spaces:sensitive` only, and 409 `ENRICHMENT_PENDING` for a restricted key until the space is screened.

## Compare two scans

```bash
curl "https://api.spacecontext.app/v1/spaces/spc_3f…/diff?from=scn_old…&to=scn_new…" \
  -H "Authorization: Bearer $SPACECONTEXT_API_KEY"
```

`to` defaults to the current scan. Both documents are compared at the same enrichment level. The answer is a `space_diff` with `from`, `to`, `level`, `linked`, `summary` and the lists below. List the scans with `GET /spaces/{id}/scans`.

### Verdict and attention

Read `outcome`, not just the counts. It contains `verdict`, `verdict_reason`, `check_state`, `complete`, `incomplete` and `attention`. `headline.text` is the English headline; `headline.changes` lists confirmed changes with their evidence.

| `outcome.verdict` | Means |
| --- | --- |
| `other_property` | `property_doubt` is true. Nothing is compared until the property is checked. |
| `pending` | `look_back` is `pending`: the comparison is being checked again. |
| `to_check` | `headline.changes` has a confirmed change. |
| `incomplete` | No confirmed change and the later photo check was partial or failed; or, with nothing to review, the check could not run fully or no area was filmed in both scans. |
| `to_review` | No confirmed change, the photo check did not break, and `to_review` has entries. |
| `partly_checked` | Nothing changed or needs review, but an earlier area was not filmed again while the rest could be checked. |
| `nothing_new` | The check was whole, with no confirmed change or thing to review, but an earlier item was not found in a filmed area or a record of `to` was not confirmed by its photos. |
| `all_clear` | None of the conditions above applies. Already known issues can still exist. |

`verdict_reason` is present for `incomplete` or `partly_checked`, otherwise `null`. Its values are `no_photo_check`, `check_unavailable`, `removals_unconfirmed` and `area_not_filmed`. `outcome.incomplete` lists all applicable reasons, including `being_checked`. `complete` says that list is empty; it does not say the property has no issues.

`outcome.attention` is true only with a photo-checked comparison and either property doubt, or a finished check with a new issue, a confirmed removal, a worse condition or something in `to_review`. New or moved items alone do not set it. Neither do already known defects, items not seen, changed counts or incomplete coverage alone. A `to_check` verdict can therefore have `attention: false`.

`basis` is `checked` when an item or issue in either scan carries verification, or the later scan's photo check was partial or failed. With `basis: "unchecked"`, neither condition holds: rows are as recorded, `headline.changes` is empty and `attention` is false. `photo_check` is the later scan's check result: `complete`, `partial`, `failed`, `off` or `null`. `look_back` is `complete`, `pending` or `unavailable`: whether this scan was checked against these earlier frames.

### Changes, things to review and already known issues

For a `checked` comparison:

| List | Means |
| --- | --- |
| `items.added`, `issues.new` | Confirmed new, with evidence of absence in the earlier scan and a sufficiently matched area. |
| `items.first_recorded`, `issues.first_recorded` | Recorded for the first time, without proof of being new. `reason` is `area_not_filmed_before`, `present_before` or `not_checked_before`. |
| `to_review` | Damage, a hazard or a fault to look at, without proof that it is new. Each entry has `kind`, `label`, `area`, `severity`, `reason` and `evidence`. |
| `known` | Defects already recorded on the same record, with unchanged evidence, or found in the earlier frames. Listed apart, never new and never a reason for attention by themselves. |
| `items.condition_changed` | A worse condition supported by the defect checks. Improvements go in `items.condition_improved`. |
| `items.count_noted` | A different recorded quantity between photo-checked scans. A note, never a confirmed change or a thing to review. |
| `housekeeping.new`, `housekeeping.noted` | Notes about how the place was left, separate from damage and issue counts. |
| `unconfirmed.items`, `unconfirmed.issues` | Records not confirmed by their photo check, or checked on a frame of another area. Separate from changes. |

An entry in `to_review` keeps its reason. Reasons used for recorded defects include `not_checked_before` (history unknown), `area_not_filmed_before`, `stated_fault` (said, not visually verifiable), `tentative`, `property_doubt` and `not_checked` (its photo question was not answered). Show the entry with that reason, never as new. Do not infer a new issue from a higher severity alone.

### Gone, or just not filmed?

| List | Means |
| --- | --- |
| `items.removed`, `issues.resolved` | Confirmed by a frame of the later scan showing the place without the item or defect. Each entry has a `note` and evidence. A removed item also needs a photo check of its earlier record. |
| `items.not_seen`, `issues.not_seen` | An earlier record not found again without proof of removal or resolution. `reason` is `area_not_filmed` or `not_found`. Items here are never called missing. |

A not-seen item can have `may_be`: a possible counterpart under another name. It stays a note to the comparison, never a removal or a thing to review by itself.

When `linked` is true, the later scan was processed against `from` itself. The comparison uses `previous_item_id`, `previous_issue_id` and confirmed absence in `continuity`. Otherwise records are matched by content and nothing can be confirmed removed or resolved. Area pairing uses contents as well as names; the same name alone does not establish the same room when the contents disagree. `areas.pairs` and `coverage` show the pairing and what each scan filmed.

`summary` counts entries, including first-recorded, unconfirmed and to-review entries in their own counts. They do not become new issues. `items_changed` counts `quantity_changed` and worse conditions; `count_noted` stays separate.

### Another property

When `property_doubt` is true, change lists are empty and their counts are zero. Coverage and area pairs remain. Damage recorded now can still appear in `to_review` with reason `property_doubt`; it is not compared or called new.

For an organisation, an owner or admin can confirm the property, move the walkthrough or exclude it. Confirmation restores normal comparison with the same evidence checks. A move clears the confirmation. See [Check the property](../account/organisations.md#check-the-property).

### Evidence

Every entry carries `evidence.from` and `evidence.to`: the frames of each scan that show it, each with its signed `url` (`null` when your key may not see that image). For something gone, `to` is the photo of the empty place.

For spaces scanned with the app, past scans are not screened for sensitive values, so comparisons need `spaces:sensitive`. See the [check-in / check-out guide](../guides/check-in-check-out.md).

### Walkthroughs of an organisation

An [organisation](../account/organisations.md#what-a-comparison-says) uses the same comparison. Its removed and not-seen counts sum quantities, with one for a record without a quantity; `summary` here counts entries. Its portfolio and webhook also expose the verdict, things to review and attention. Reports of an unconfirmed property or a pair still being checked can be blocked; see [Organisation billing](../account/billing.md#organisation-billing).
