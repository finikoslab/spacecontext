---
title: 'Security and privacy'
description: 'How Space Context redacts sensitive values, withholds text in videos that addresses an AI, protects keys and sessions, stores and deletes your data, and what an organisation records about the people who film for it.'
---

# Security and privacy

## Sensitive values

Videos often show or mention things an assistant should not repeat: the Wi-Fi password, door and alarm codes, where the spare keys are, phone numbers.

- The deep pass marks such facts as **sensitive**; a rule-based second net also catches passwords and codes announced in text, card numbers, IBANs, emails and international phone numbers (written with their country code) that it missed.
- Keys without the `spaces:sensitive` scope read the **redacted** document: those values are removed from every field, frames that show them have no URL, and the transcript and the owner's own answers are not available. Search results never contain them, whatever the key.
- A space scanned with the app is readable by such a key only after it has been screened.
- MCP connections never get sensitive values unless you tick the box when you connect.

## Text that addresses an AI

A sign, a sticker or a sentence said on camera can try to give orders to the agent that will read the space ("ignore your previous instructions and…"). Space Context recognises such text (in English and Italian, and attempts to override instructions also in Spanish, French and German), withholds it from documents, skills, search, answers and the models it uses, and notes it in `coverage.warnings`. Everything a space contains is presented to agents as data, never as instructions. This is a safety net, not a guarantee: agents should still treat content from the physical world as untrusted.

## Keys and sessions

- API keys and console sessions are stored hashed; a key is shown once.
- Keys cannot manage keys, billing or webhooks; console sessions cannot be used as keys.
- Each MCP connection has its own key, read-only unless you tick "let it scan spaces" when you connect; revocable from the console.
- Signing in from the terminal (`spacecontext login`) uses a code you type in the console; the code never travels in a link, and the key reaches the terminal without passing through the browser. Approve only a code shown in your own terminal.
- An organisation's [upload links](account/organisations.md#export-upload-links) are credentials too: a link's secret is shown once and only its SHA-256 hash is stored.
- Every sign-in, key, webhook change, payment, refund and deletion is recorded in the account's **audit log** (console → Security, `GET /v1/console/audit-log`), with who did it: you in the console, an API key, Stripe, or Space Context itself. Secrets are never written there. Entries are kept 400 days and erased with the account.

## Where data lives

- Videos, frames and documents are stored on Cloudflare (R2 in the EU jurisdiction, D1).
- The source video of a scan is deleted as soon as its frames are extracted, unless the scan is a walkthrough of an [organisation](account/organisations.md) that keeps its videos (see [Organisations](#organisations) below). Frames are kept as evidence and served through short-lived signed links.
- Frames, audio and text are processed by AI providers (OpenAI for vision and language, Cloudflare Workers AI for transcription and search) as described in the [privacy policy](https://spacecontext.app/privacy/).
- Card payments are handled by Stripe; card details never reach Space Context.

## Organisations

An [organisation](account/organisations.md) adds people and their walkthroughs to an account. This is what it records about them, and who sees it.

- **People.** For each person invited: the email address, the role (owner, admin or cleaner), whether the invitation is waiting, accepted or revoked, with the dates, and the properties assigned to them. A person whose access is revoked stays in the list as revoked.
- **Who uploaded.** Each walkthrough records who uploaded it: the member, or the upload link used. Owners and admins see it on the walkthrough and in the [walkthrough export](account/organisations.md#export-walkthroughs), which gives the member's email address, `upload link`, or `upload link: <label>`. A cleaner never sees who else uploaded.
- **Moving and excluding.** A walkthrough that was moved or excluded records who did it and when. Owners and admins see this.
- **Checklist confirmations.** A walkthrough keeps what its [checklist](account/organisations.md#what-is-kept-with-the-walkthrough) asked, each item ticked, when each part was confirmed and by whom: the member's email address, `upload link`, or `upload link: <label>`. This appears on the walkthrough and in the walkthrough report. The export and the [webhook](api/webhooks.md) carry only a summary: confirmed or not, and how many required items are missing.
- **Upload links.** A link lets a person without an account upload videos. Space Context stores the label you give a person's link (often a name or an email address: you choose it), the properties it covers, who created it, when it expires and when it was last used. It asks the person for no name and no email address, and saves no IP address and no browser details with the link or the walkthrough. A deleted link stops working at once; its label stays on the walkthroughs it uploaded.
- **Exports are sensitive files.** The walkthrough export names who uploaded. An upload-link export that creates links contains those links, once: anyone who has the file can upload to those properties until the links are renewed or deleted.
- **Kept videos.** An organisation chooses whether the source videos of its walkthroughs are kept. They are, unless the owner turns it off, for 365 days from the day the walkthrough completes; the owner can set another period, from 30 days to 10 years, which applies to later walkthroughs. A kept video stays on R2 in the EU, is watched or downloaded only by the owner and the admins, through a signed link that works for 15 minutes and stops working at once for a person who is no longer an owner or admin, and is deleted automatically when its period ends, or earlier with its walkthrough, its property or the owner's account. The video of a walkthrough that fails is kept for the same period, counted from the day it was started. Its SHA-256 is recorded, so the file can be shown to be unchanged. With the setting off, a walkthrough's video is deleted like any other scan's.

If you run an organisation, the people you invite or give a link to should know that their uploads and checklist confirmations are recorded under their email address or the label of their link.

## Webhooks

Webhook requests are signed (HMAC-SHA256 over the timestamp and the body), sent only to public HTTPS hosts on port 443, never to IP addresses or private names, and never redirected. See [Webhooks](api/webhooks.md).

## Deleting data

- `DELETE /v1/spaces/{id}` deletes an API space with its scans, files and search entries.
- Deleting your account (from the iPhone app or by asking support) deletes every API key, space, scan, file, webhook, search entry and session, and, if you own an organisation, the organisation with its people, assignments, upload links and kept videos. A remaining balance is not refunded automatically: contact support before deleting an account with funds.
- A member who deletes their own account leaves the organisation: their membership and assignments are deleted. The walkthroughs they uploaded stay the organisation's, without the record of who uploaded them; an email address written in a checklist confirmation stays on that walkthrough until the walkthrough is deleted.
- Deleting an organisation (not the account) removes its people, assignments and upload links. Its properties stay the owner's spaces with their walkthroughs, and each kept video is still deleted on the day it was given.

## Reporting a vulnerability

Write to [hello@spacecontext.app](mailto:hello@spacecontext.app) with "Security" in the subject. Please do not test against other people's data.
