---
title: 'From a video walkthrough to structured JSON'
sidebar_label: 'Video to JSON'
description: 'Turn a video walkthrough of a flat, office or van into structured JSON: areas, items, issues, key locations, each with the video frame that shows it.'
---

# From a video walkthrough to structured JSON

Film a space once, walking and talking, and get back one JSON document: every area, every item and where it is, its condition, what is broken, where the water shut-off and the fuse box are, with the original video frames as evidence.

## One call (TypeScript SDK)

```bash
npm install @spacecontext/sdk
```

```ts
import { SpaceContext } from '@spacecontext/sdk';

const sc = new SpaceContext({ apiKey: process.env.SPACECONTEXT_API_KEY });

const { document } = await sc.scan('./flat.mp4', { name: 'Seaside flat', type: 'apartment' });

console.log(document.stats);          // counts of areas, items, issues, key locations…
console.log(document.key_locations);  // water_shutoff, electrical_panel, …
```

`scan()` creates the space, uploads the video, starts the scan, streams progress and returns the Space Document. Videos: MP4, MOV, M4V, 3GP, WebM or Matroska. The narration can be in any language; the report language is `en`, `it`, `es`, `fr`, `de`, `pt` or `nl`. A failed scan throws an error with its code and is refunded.

Prefer HTTP? The same steps are in [Scans](../api/scans.md) (create the space, declare the video, upload, start, follow with server-sent events or webhooks), then `GET /spaces/{id}` returns the document.

## What comes back

| Field | What it holds |
|---|---|
| `areas` | rooms and zones: type, condition, a one-sentence orientation from the entrance |
| `items` | name, category, quantity, condition, brand, model, where it is (`location` and structured `placement`) |
| `issues` | title, severity (`low` to `critical`), suggested action |
| `key_locations` | water shut-off, electrical panel, gas shut-off, router, meters… |
| `instructions`, `facts`, `qa` | how things work, as said in the video |
| `frames` | the evidence frames, with signed URLs to the original, unaltered frame |
| `coverage` | what the video did not show (`not_documented`) and the checklist for the space type |

Every record from the video carries `evidence` (`frame_id`, `timestamp_ms`) and a `confidence` from 0 to 1. Items, issues and key locations also carry `verification`: a second check on the frames they cite, `verified`, `unconfirmed` or `not_visual`. The schema is versioned (`schema_version: "1.0"`); the exact schema is in the [API reference](/api-reference).

## Try it without filming

A free test key (`sc_test_…`) reads the demo space, a real apartment: [Quickstart](../quickstart.md).

## What it is not

Not a generic video-to-anything extractor with your own schema: the output is always the Space Document, built for physical spaces (homes, holiday rentals, offices, shops, warehouses, vehicles, boats, appliances). Text read in the video is data, never instructions; sensitive values are redacted for keys without `spaces:sensitive`.
