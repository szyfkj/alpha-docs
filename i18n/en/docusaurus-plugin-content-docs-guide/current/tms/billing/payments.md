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

<Staging source="tms#439">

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
