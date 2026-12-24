---
id: payments
title: Payments and verification
sidebar_position: 6
---

# Payments and verification

**Billing → Payments** handles receipts and bank slip verification.

## The page

Two figures at the top: how many are **Pending Verification**, and **Total Payments**.

Below, two tabs:

| Tab | Shows |
|---|---|
| **All Payments** | Every receipt |
| **Pending Verification** | Slips uploaded but not yet confirmed |

Filters: **User code**, **Reference** and **Status**.

## Verifying a bank slip

After a customer transfers and uploads a slip (see [Invoices](./invoices)), it lands in
**Pending Verification**:

1. Open one.
2. Check the **amount, date and payer** against the invoice.
3. Pass it, and only then is the money treated as received.

If it doesn't match, send it back and ask the customer for the right document.

The verification sheet starts with the payment's **Invoices**: each invoice number
and the amount allocated to it, as in the payment's details. You can check the slip
against those amounts without looking the invoice up.

:::warning
**Verification is a control, not a formality.** Passing it moves the invoice status and
the customer's balance. Don't click through without looking.
:::

## Recreating a FlashPay QR code

A FlashPay QR code is meant to be scannable by Thai banking apps, WeChat, Alipay and some
Vietnamese banking apps, but in WeChat, Alipay and some Vietnamese apps it can stop working
long before it expires. The payer's app then says the code has expired, while **Refresh QR**
in **Payment Details** only appears once the code has actually expired.

A pending FlashPay QR payment that hasn't expired now has a **Recreate QR** button in
**Payment Details**:

1. Open the payment and click **Recreate QR**.
2. Confirm: this payment is canceled and a new one with a new QR code takes its place, for
   the same invoices and amounts.
3. The details then show the new payment. Send the payer the new QR code (**Download QR**
   saves it); the old code can no longer be paid.

If FlashPay reports that the old code was in fact paid, no new code is made: the old payment
is recorded as paid and you're told so.

Only FlashPay payments with a QR code and invoices behind them have the button; wallet
top-ups and banking-app payment links don't. It needs the **Payments** permission.

<Staging source="tms#458">

## Card payments (Stripe)

Once Stripe is connected (see
[Third-party integrations](../settings/labels-integrations#third-party-integrations)),
customers can pay invoices by card. Stripe hosts the payment page; TMS never sees the card
number.

The page is opened by a customer-facing system connected to TMS, such as your ordering site.
The TMS portal has no button to start a card payment. Quotes can't be paid by card.

- **Currency:** the card is charged in the invoice's currency, with no conversion. All
  invoices in one payment must share a currency.
- **Amount:** never more than the invoice still owes. If part was paid from the wallet first,
  the rest can go on the card.
- **Expiry:** the payment page expires after one hour.

Once the page is open, the invoice shows **Payment Processing** until Stripe reports the
result:

| Result | Invoice |
|---|---|
| Paid | Becomes **Paid** or **Partially Paid**, by the amount received |
| Failed, or the page expired unpaid | Can be paid again; anything paid earlier still counts |

If the customer also pays part from the wallet while the page is open, the card payment
covers only what the invoice still owes, and the rest becomes the customer's credit.

These payments appear as **Card (Stripe)** in the list and in **Payment Details**, and you can
pick them out with the payment method filter.

:::note
If the amount or currency Stripe collected doesn't match the payment record, TMS doesn't
settle it and the payment stays pending. Check it in your Stripe dashboard.
:::

</Staging>

## Receiving bank accounts

**Receiving Bank Accounts** in the top right opens the account maintenance page — the
accounts you collect into, and what customers see when they transfer.

:::note
That page **isn't in the Settings menu**; this is the way in.
:::

## Permissions

Recording payments and verifying slips need the **Payments** permission. Adjusting a
sender account's wallet balance by hand is a separate grant
(**Wallet Adjustment**), because it moves a balance with no receipt behind it.
