---
title: 'Pricing and billing'
sidebar_label: 'Billing'
description: 'Organisation comparisons, pilots, subscriptions and report charges; the separate API balance, saved cards, Stripe top-ups, taxes, invoices and refunds.'
---

# Pricing and billing

Reading, searching and asking spaces are included. **Live scans outside an organisation** are paid from a **prepaid balance in US dollars**.

| | Price |
| --- | --- |
| Test keys | Free, within the [limits](../limits.md) |
| First live scan of a new account | Free while monthly free scans last, one free scan per card (see [Add a card](#add-a-card)) |
| Each live scan after that | **$1.00**, charged when the scan starts |
| Taxes | Prices exclude applicable taxes, added at checkout where they apply (see [Taxes](#taxes)) |
| Failed scans | Refunded automatically |
| Live scans, and live keys that can scan | Need a card on file: saved in the console without a charge, or a top-up already paid |

**Agents with a crypto wallet** can skip the card and the console: they pay in USDC on Base or Solana and get a key in the same call. See [Agents that pay (x402)](agent-payments.md).

Spaces you scanned with the iPhone app are readable through the API, the console and MCP with the same account, at no cost. Billing stays separate: the app's credits and Space Context Pro are App Store purchases; API scans outside an organisation use the balance, never app credits. Organisation walkthroughs have the separate billing below and never debit this balance.

## Organisation billing

Organisation billing is separate from the API balance and App Store credits. The following applies where organisation billing is enabled for the organisation. Owners and admins can read billing; only the owner can change billing details, buy a pilot, subscribe or open the Stripe billing portal. Cleaners cannot see billing. Invoice amounts and dates are visible to admins; invoice and portal links are for the owner.

| | GBP price and access |
| --- | --- |
| Free comparison | Two walkthroughs of one property, with their report, before the organisation has paid. The owner's free comparison cannot be used again by opening another organisation. |
| Pilot | £190 through Stripe Checkout, for up to 10 properties and 30 days. It begins after Stripe confirms payment. Comparison reports are included. |
| Subscription: 1–49 active properties | £19 per property per month |
| Subscription: 50–199 active properties | £15 per property per month |
| Subscription: 200 or more active properties | £12 per property per month |
| Comparison report on a subscription | £19 on request, added to the invoice. |

The subscription uses volume tiers: every property is at the rate of the tier reached. Active properties are the organisation's live spaces, including ones with no walkthrough yet. Quantity follows that count automatically unless a manual billing quantity has been set. The billing response gives the quantity and currency in use. These are GBP prices; other enabled currencies use their configured Stripe prices. Applicable tax follows the billing details and Stripe price.

Walkthroughs covered by organisation billing need no separate developer card on file. The organisation must still have upload access through its free comparison, pilot or subscription. Without that access, an upload is refused with `402 ORGANISATION_BILLING_REQUIRED`.

### Requesting a comparison report

A report is paid once per organisation, property and walkthrough pair. Asking again in another month or language does not charge it again. A different baseline is a different pair. A report of one walkthrough alone has no comparison charge; it is available only while report access is available.

For a new charge, a console session must send `confirm_charge: true` and the price shown. POST requests send `expected_charge` with `amount_minor` and `currency`; GET requests send both `expected_amount_minor` and `expected_currency`. Without a complete confirmation the request answers `402 ORGANISATION_BILLING_REQUIRED` with `reason: charge_confirmation_required` and the price. API-key callers act for the organisation and may omit confirmation and the expected price to accept the current price.

An expected price is checked for every caller who supplies it. A different amount or currency answers `409 REPORT_PRICE_CHANGED`, with `reason: charge_amount_changed` and the current `amount_minor` and `currency`. Nothing is charged or counted. Currency matching ignores case. Included reports and pairs already counted need no price confirmation.

A pair still being checked answers `409 INVALID_STATE`: no report is handed over or charged. A walkthrough that may be of another property is not charged until an owner or admin confirms the property or corrects the walkthrough. The console can return a free warning PDF; public report requests and signed report links answer `409 INVALID_STATE` with `reason: property_unconfirmed`. See [Check the property](organisations.md#check-the-property).

### Failed payment and cancellation

A failed subscription payment enters `past_due` with 7 days of full access. Further payment attempts do not restart those days. After that, access is read-only: uploads and new reports stop.

When a subscription ends, records remain readable and exportable for 30 days. Uploads and report generation stop. After those 30 days, reading and export also close until a new subscription is paid. This does not itself delete the records. The evening summary stops once billing access has ended, even if its switch is on.

## Add a card

A **live key that can scan** (`scans:write`), whether you create it in the console, approve it for `spacecontext login` or allow scanning when you connect an assistant, needs a **card on file or a top-up already paid**. [Test keys](api-keys.md#test-and-live) and read-only live keys never do. With neither, creating such a key answers `402 PAYMENT_METHOD_REQUIRED`.

In the console, open **Billing → Add a card** (a new account also finds it in the **Get started** checklist of the Overview). As for a top-up, you first accept the billing terms (below). A **Stripe Checkout** page saves the card and **charges nothing**; your bank may ask you to confirm it with **3-D Secure**. The card counts once Stripe confirms it.

- The card is stored by Stripe, never by us. It is the same saved card that automatic top-up uses, but saving it does not turn automatic top-up on.
- **One free scan per card.** The first live scan of a new account is free while monthly free scans last, but a card brings a free scan only once: if the first card the account saves or pays a top-up with was already used on another Space Context account (even one since deleted), the account gets no free scan. Nothing is charged either way, and `free_scans_remaining` in the wallet says whether the free scan is there.
- Scans are paid from the balance: the card is charged only by a top-up you make or an automatic top-up you turn on.
- A new card replaces the previous one. **Remove saved card** deletes it from Stripe; keys you already created keep working.

## Add funds

In the console, accept the billing terms (below) and choose a top-up amount in **Billing**. You are taken to a **Stripe Checkout** page. Pay by card, and you come back to the console. The balance updates when Stripe confirms payment.

![Billing in the console: the balance with its top-up buttons, the automatic top-up settings and the spend of the last 30 days](/docs/console/billing.jpg)

- Amounts from $10 to $500 per top-up, in dollars and cents, in the console as in the API.
- Buying as a company? Add your [invoice details](#invoices-and-company-details) first, so the invoice has your company name and VAT number.
- The balance never expires and is used only for API scans.
- Tick **Save the card for automatic top-ups** to allow automatic top-up later; that card is also the card on file that live keys that can scan need. The card is stored by Stripe, never by us. Saving another card later replaces it, and the previous one is removed from Stripe.

## Taxes

Prices and top-up amounts are in US dollars and **exclude applicable taxes**. Where a tax such as VAT, GST or sales tax applies, Stripe's payment page adds it on top, from your billing address and, for a business, your tax ID, and the invoice shows it. Your balance receives the credit amount before tax.

- A business with a valid VAT number in another EU country is invoiced under the **reverse charge**, with no VAT added.
- Set your [invoice details](#invoices-and-company-details) before you pay. Automatic top-up needs them, since it is charged without you on the page.
- A refund to your card includes the tax on the refunded amount; your balance gives back the credit it bought.

## What you accept when you add funds

You accept these terms **once**, with a box in the console the first time you add credit or save a card. After that the console does not ask again: Stripe's payment page repeats them next to its pay button. When the terms change, the box is shown once more for the new version.

- **The credit is supplied at once.** It is added to your balance as soon as the payment succeeds, and the scans you start use it: you ask for it to be supplied now.
- **Credit already used cannot be refunded.** A scan that fails is refunded to your balance automatically (see below). Money goes back to a card only if you ask: write to support about unused credit.
- **Unused credit never expires.**
- **Amounts exclude applicable taxes.** Where tax applies, it is added on top and shown on the invoice (see [Taxes](#taxes)); the balance receives the amount before tax.
- Payments ask your bank for **3-D Secure** when your card supports it, and request the statement descriptor suffix **SPACECONTEXT**.
- The console records the time you accepted, the version of these terms and your IP address. That record, the ledger and your usage are what we show Stripe if a payment is disputed.

## Automatic top-up

With a saved card, the console can top up for you:

- **When the balance is below**: the threshold, in dollars.
- **Add**: the credit to add, from $10 to $500. Where tax applies, the card is charged this amount plus the tax, and the balance receives the amount.

A top-up is attempted right after a paid scan starts and leaves the balance below the threshold. It is also attempted when the balance cannot pay for the next scan, and when a scan is refused for insufficient funds; in that last case the next attempt to start can succeed. Two attempts are at least 10 minutes apart, with at most 3 per day.

If the bank declines the card, automatic top-up turns itself off, the console shows the reason, and the `wallet.auto_recharge_failed` [webhook](../api/webhooks.md) is sent. Fix the card with a manual top-up and turn it back on. **Remove saved card** turns automatic top-up off and deletes the card from Stripe's customer record.

## When scans are charged and refunded

These rules are for scans paid from the API balance.

1. `POST /v1/scans/{id}/start` charges the scan in a single atomic step: the free scan first, while monthly free scans last, then the balance. If neither covers it, the start answers `402 INSUFFICIENT_FUNDS` with `balance_cents` and `price_cents`, and `free_scan_cap_reached` when the account still had a free scan and this month's free scans were already used up. Nothing is charged.
2. A scan that fails (unreadable video, nothing recognisable, processing error, or more than 2 hours of processing) is refunded once, automatically, and its files are deleted (except the video of a walkthrough that an [organisation](organisations.md) keeps: see [Security and privacy](../security-and-privacy.md#organisations)).
3. A scan cancelled before it starts was never charged.

## The ledger

**Billing → Activity** lists every movement with the balance after it: top-ups, scans, refunds, free scans, card refunds and disputes. The balance is always the sum of the ledger, and it is checked every night.

If you ask your bank or Stripe for a refund of a top-up, the refunded amount is taken from the balance; if a payment is disputed, it is taken while the dispute is open. The balance can then go below zero until you add funds.

## Invoices and company details

Payments are processed by Stripe on behalf of Finikos S.r.l. **Every top-up has an invoice**, automatic top-ups included, made out to the details on file when it is issued.

### Set your details

In the console, open **Billing → Invoice details**, choose **Individual** or **Company**, and save:

- **Name**, or the **company name**; the **billing email** that receives the invoices (your account's email to start with); the **billing address** and its country.
- **VAT number**, for a company. It is required for a company in the EU (a business in another EU country pays no VAT: reverse charge) and optional elsewhere. Type it with its country prefix, as in `IT12345678901` (the backend adds the prefix for an EU or UK tax ID when omitted). The API returns Stripe's verification status after saving.
- **Italian customers.** A company gives its **Codice destinatario SDI** (7 characters, 6 for a public administration) or its **PEC** address for the electronic invoice: both fields are optional. An individual can add their **codice fiscale**.

Set them **before you pay**: invoices already issued do not change. If you have not set them in the console, Stripe's payment page lets you give them while paying: tick the box for purchasing as a business and enter the company name and VAT number there. Once your details are on file, the payment page no longer asks for them, and the name and address of the card you pay with never replace them: a company paying with a card in someone's name still gets its own invoice. The details are kept by Stripe with your customer record; the [privacy policy](https://spacecontext.app/privacy/) says how they are used.

### Download your invoices

**Billing → Invoices** lists every invoice with its date, number, amount and status, its page and its PDF. The API returns them at `GET /v1/billing/invoices`.
