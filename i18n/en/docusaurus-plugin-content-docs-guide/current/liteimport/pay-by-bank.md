---
id: pay-by-bank
title: Paying by bank (Vietnam)
description: "A Vietnamese storefront asks which bank the customer pays from, then gives a payment code that bank's app can scan: how to turn it on, what customers see in the Zalo mini-app and in chat, and what staff handle."
sidebar_position: 11
---

# Paying by bank (Vietnam)

FlashPay issues a Thai payment QR code, which only some Vietnamese bank apps can scan. With this feature on, the storefront first asks **which bank or wallet the customer will pay from**, then gives them the right payment code. Customers never have to choose a payment method.

| The customer's bank | The code they get | Confirmed |
|---|---|---|
| BIDV, VietinBank, Sacombank, TPBank, Nam A Bank, Woori Bank | A FlashPay QR code, charged in Thai baht | Automatically, soon after they pay |
| Any other bank or wallet (Vietcombank, Techcombank, MB Bank, MoMo or ZaloPay, for example) | A VietQR bank transfer code, paid in dong, with the amount and transfer note filled in | After reconciliation; the page tells customers within 1 business day |

## Turning it on

There is no separate switch. The feature is on when all of these are true:

- **The company sells to Vietnam.** We set the market; contact us to change it. A company with no market set whose chat channel is Zalo also counts as Vietnamese.
- **Orders are settled in Vietnamese dong (VND).** See [Settling in Vietnamese dong (VND)](./index.md#settling-in-vietnamese-dong-vnd).
- **FlashPay and bank transfer are both enabled.**

If you already use FlashPay:

1. In the dashboard, go to **Settings → Bank Accounts**, click **Add account** and add a VND receiving account: set **Currency** to VND, pick the **Bank** from the list, and keep it **Active**.
2. Go to **Settings → Payment**, enable **Bank Transfer** and save.

**Pick the bank from the list; don't type it in.** An account whose bank was typed in gets no VietQR code, so customers see only the account details and enter them by hand. To fix an account saved that way, edit it and pick its bank from the list.

Companies that don't meet these conditions don't ask for the bank. For the payment codes that VND orders get in chat, see [Settling in Vietnamese dong (VND)](./index.md#settling-in-vietnamese-dong-vnd).

## Paying in the Zalo mini-app

The mini-app is in Vietnamese or English; the English wording is used here.

1. After the order is sent, the payment page asks **Which bank or wallet will you pay from?** The customer taps their bank. If it isn't on the first screen, they tap **Other bank** and search, and if it isn't there either, **My bank isn't here**. Customers who have paid before can tap **Use again** to pay from the same bank as last time.
2. The page shows the payment code. The customer can save the QR image and pick it in their bank app to pay. A FlashPay code shows the amount it charges in baht and the time left to pay. Under a bank transfer code, the customer can open the account details to enter them by hand.
3. After paying, the customer taps **I have paid**. Once a FlashPay payment arrives, the page shows that it succeeded. For a bank transfer, the page says the transfer is being checked and doesn't need to be sent again.

Other cases:

- **The FlashPay code can't be scanned:** **Can't scan? Pay by bank transfer** replaces it with a bank transfer code. Choosing the same bank again for this order still gives a bank transfer.
- **A different bank:** **Change bank** goes back to the list.
- **The code has expired:** the page asks customers who have already paid to wait and not pay again. Anyone who hasn't can tap **Create a new code**.
- **Paying in chat instead:** **Get this code on Zalo OA** copies the order message with the chosen bank, ready to paste and send in the chat.
- **No code can be created** (every receiving account has reached its monthly cap, for example): the page asks the customer to message staff on Zalo.

## Paying in chat

When a customer sends an order's payment code in chat, the bot replies with a code for the bank named in the message, or asks which bank they will pay from. Customers of the Telegram mini-app also pay in chat, in the same way.

- **For the next 24 hours,** the customer can just reply with a bank name ("bidv") or say that the code can't be scanned ("can't scan", "không quét được"). The bot sends the matching new code, and the order's payment code isn't needed again.
- **If a bank transfer code can't be scanned either,** the bot sends the receiving account, amount and transfer note, for a transfer by hand.
- **If the customer sends a transfer slip within 7 days,** the bot replies that it arrived and is being checked. A slip never marks the order as paid; the transfer still has to be reconciled.

## What staff handle

- **Confirming bank transfers:** import the bank statement in **Reconciliation** and match the payments. Customers are told 1 business day, so import statements every business day.
- **No payment code could be created:** the chat is reopened with a private note asking staff to send the customer the payment details. Check the receiving accounts and their monthly caps under **Settings → Bank Accounts**.
- **An order was paid twice:** after a customer switches to a new code, the earlier FlashPay code can still be paid for a day, so both may be paid. A private note in the customer's chat then lists the payments. Check them and give the extra payment back; it isn't refunded automatically. Companies without this feature get the same note when an order is paid twice.

## What it doesn't cover

This is only for paying storefront orders. Customers aren't asked for their bank when they pay a shipping invoice, or on the payment page of the web storefront.
