---
id: pay-once
title: Paying shipping once, at checkout
description: "How Liteimport storefront customers pay international shipping together with the goods at checkout, when they can, and how shipping out, billing and refunds work afterwards."
sidebar_position: 9
staging: liteimport#207
---

# Paying shipping once, at checkout

Normally customers pay only for the goods when they order, and pay international shipping after the parcels reach the China warehouse and are weighed. With this feature on, customers can pay for a smaller order and its shipping to their door in one payment at checkout. Once the parcels arrive, they are combined and shipped automatically, with nothing more for the customer to pay.

## Turning it on

The feature is turned on per company and is off by default. Contact us to turn it on. While it is off, the cart, checkout and order pages stay as they were.

These need to be in place first:

- **The Consolidation Model is "Origin warehouse (e.g. Vietnam)":** set it under **Settings → Integrations → Alpha Cargo** in the dashboard. For a company on "Destination warehouse (e.g. Thailand)", customers can only pay shipping after weighing.
- **Your TMS is connected to the warehouse system, with a rule that tells the warehouse about payments:** once the shipping is settled, this rule asks the warehouse to consolidate and pack. For the steps, see [Have the warehouse consolidate once a master is paid](/guide/tms/settings/automation#have-the-warehouse-consolidate-once-a-master-is-paid-alpha-wms). Without the rule, the parcels stay in the warehouse and aren't packed.
- **The shipping service used after consolidation allows billing on estimated weight:** otherwise the TMS bills only the minimum charge. Please check this one with us.

:::note[The web storefront only takes Thai addresses for now]
The web storefront's delivery address page can only look up areas by Thai postal code, so customers can't add an address in Vietnam or another country there. Without a usable delivery address they can't pay once, so customers elsewhere may not be able to use this feature on the web; see [Shipping fees in the web storefront](./index.md#shipping-fees-in-the-web-storefront). The Zalo mini-app's checkout offers the same choice, and its address page picks from Vietnam's provinces, cities and districts. So does the Telegram mini-app's, where customers of a company serving Russia, Kazakhstan or Myanmar pick from that country's regions. Before turning the feature on, check with us that your customers can add an address in their country.
:::

## Whether a customer can pay once

The weight and volume of the whole checkout are estimated from its products, with every seller's items added together. **Estimated weight** in the cart shows the result and how close it is to the bulk rate.

| Order size | What the customer sees |
|---|---|
| Smaller | A choice between **Pay once** and **Pay shipping later** |
| May reach 20 kg or 0.12 m³ | **Bulk rate**: shipping is paid on the real weight after arrival, and can't be paid once |
| Can't be estimated | **You pay for shipping after weighing** |

When an estimate is uncertain, the most the order could weigh or measure is what counts, so an order estimated a little under 20 kg may still be treated as bulk. 20 kg and 0.12 m³ are the defaults; contact us to change them.

## Choosing at checkout

The checkout page asks **How would you like to pay for shipping?** Where paying once is possible, it is selected by default:

- **Pay once:** the total includes shipping to the customer's door. The customer needs a delivery address first, and can pick another one with **Change** next to **Deliver to**.
- **Pay shipping later:** as before, shipping is paid after weighing, and the parcels can be combined with other orders. The page shows an approximate shipping price when there is one.

The pay-once price is what the TMS charges for the estimated weight, the delivery address and the chosen shipping service, plus a percentage to cover estimates that turn out too low. The percentage is set per company; contact us to check or change it.

In these cases the page gives the reason, and the customer can still order and pay shipping after weighing:

- The delivery address can't be found, or the chosen shipping service doesn't deliver there. The customer can try another address or service.
- The shipping price can't be calculated at the moment.

If the shipping price has changed when the customer places the order, or paying once is no longer possible, the order isn't created. The page asks the customer to check the new total before ordering.

## Payment

Shipping paid once belongs to the whole checkout and can't be split. A checkout with items from several sellers creates several orders. Paying from any one of them pays for the whole checkout, shown on the order page as **To pay for the whole checkout**. Once it is paid, the order page shows "Shipping to your door is paid".

## After the parcels arrive

Once the customer has paid, the rest is automatic:

1. **Waiting for every parcel:** the parcels ship together once all of them have reached the China warehouse. If some are missing, the wait is at most 7 days from the first arrival, and then the parcels that are there ship.
2. **Consolidating:** the parcels are consolidated in the TMS, using the delivery address and shipping service chosen at checkout.
3. **Settling the shipping:** the TMS shipping charges are invoiced and recorded as paid automatically. The rule above then asks the warehouse to pack.

Parcels that arrive later are consolidated and shipped separately, and the customer pays no more shipping.

:::warning
Don't consolidate these parcels by hand in the TMS. If you do, they are no longer shipped and settled automatically.
:::

### When the real shipping cost is different

What the customer paid doesn't change with the weighing:

- **The real cost is higher:** your company covers the difference, which appears as a discount on the TMS invoice. The same goes for later shipments of a checkout, for whatever the customer's payment no longer covers.
- **The real cost is lower:** only the real cost is recorded as paid in the TMS. Your company keeps the rest; it isn't refunded to the customer or kept as customer credit.

### What the customer sees

- On the **Shipments** page these parcels show as paid, without a shipping amount. The customer can't consolidate them or pay for them again.
- The customer isn't sent the message that shipping is due when parcels arrive.
- A customer who asks for a payment code for this shipping in chat is told that the invoice has already been paid.

### When a step fails

If the TMS can't be reached, for example, the step is retried automatically at intervals, without consolidating or paying twice. After repeated failures we are alerted; the dashboard doesn't show anything for now. If all the parcels have arrived and still aren't consolidated after a while, contact us.

## Cancellations and refunds

When some orders of a checkout are cancelled or refunded, shipping is priced again for the orders that are left, and the customer gets the difference back. The new price is never higher than the old one. If every order is cancelled, all of the shipping is refunded.

- **How it is refunded:** it is approved automatically and sent to the bank account the customer has saved in the storefront. An **International shipping** entry appears under **Refund Requests** on the order's page in the dashboard.
- **When the payout fails:** staff handle it as they do for a return; see [When the refund can't be paid automatically](./returns.md#when-the-refund-cant-be-paid-automatically).
- **Orders already consolidated for shipping:** refunding one later doesn't refund any shipping, because it has been spent.
