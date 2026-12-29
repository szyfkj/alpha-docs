---
id: pay-once
title: Paying shipping once, at checkout
description: "How Liteimport storefront customers pay international shipping together with the goods at checkout, when they can, and how shipping out, billing and refunds work afterwards."
sidebar_position: 9
---

# Paying shipping once, at checkout

Normally customers pay only for the goods when they order, and pay international shipping after the parcels reach the China warehouse and are weighed. With this feature on, customers pay for a smaller order and its shipping to their door in one payment at checkout. Once the parcels arrive, they are combined and shipped automatically, with nothing more for the customer to pay.

## Turning it on

The feature is turned on per company and is off by default. Contact us to turn it on. While it is off, the cart, checkout and order pages don't show paying once, and customers pay shipping after weighing.

These need to be in place first:

- **The Consolidation Model is "Origin warehouse (e.g. Vietnam)":** set it under **Settings → Integrations → Alpha Cargo** in the dashboard. For a company on "Destination warehouse (e.g. Thailand)", customers can only pay shipping after weighing.
- **Your TMS is connected to the warehouse system, with a rule that tells the warehouse about payments:** once the shipping is settled, this rule asks the warehouse to consolidate and pack. For the steps, see [Have the warehouse consolidate once a master is paid](/guide/tms/settings/automation#have-the-warehouse-consolidate-once-a-master-is-paid-alpha-wms). Without the rule, the parcels stay in the warehouse and aren't packed.
- **The shipping service used after consolidation allows billing on estimated weight:** otherwise the TMS bills only the minimum charge. Please check this one with us.

:::note[The web storefront only takes Thai addresses for now]
The web storefront's delivery address page can only look up areas by Thai postal code, so customers can't add an address in Vietnam or another country there. Without a usable delivery address they can't place a smaller order, so customers elsewhere may not be able to order on the web; see [Shipping fees in the web storefront](./index.md#shipping-fees-in-the-web-storefront). The Zalo mini-app's checkout supports paying once too, and its address page picks from Vietnam's provinces, cities and districts. So does the Telegram mini-app's, where customers of a company serving Russia, Kazakhstan or Myanmar pick from that country's regions. Before turning the feature on, check with us that your customers can add an address in their country.
:::

## Whether a customer can pay once

The weight and volume of the whole checkout are estimated from its products, with every seller's items added together. **Estimated weight** in the cart shows the result and how close it is to the bulk rate.

<Staging source="liteimport#267">

Checkouts from the AI agent cart follow the same rule; see [Smaller orders pay shipping with the goods](./ai-agents.md#smaller-orders-pay-shipping-with-the-goods).

</Staging>

| Order size | What the customer sees |
|---|---|
| Smaller | **Pay once**: shipping is paid with the order at checkout, and can't be left until after weighing |
| Estimated at 20 kg or 0.12 m³, or more | **Bulk rate**: shipping is paid on the real weight after arrival, and can't be paid once |
| Can't be estimated | **You pay for shipping after weighing** |

The estimated weight and volume are compared directly with the limits. As long as every product has an estimate, an uncertain one doesn't stop the customer from paying once. For example, an order estimated a little under 20 kg, and under the volume limit, isn't treated as bulk. If any product can't be estimated, the customer can only pay shipping after weighing. The percentage added to the shipping price covers estimates that turn out too low; see [Paying shipping at checkout](#paying-shipping-at-checkout).

20 kg and 0.12 m³ are the defaults, and admins can change both limits; see [Changing the settings](#changing-the-settings).

**Goods that need special shipping:** the estimate also looks for batteries, liquids, powders, glue and magnets. If any product has one of these, the checkout can't be paid once, however small the order, and the customer pays shipping after weighing. The checkout page explains: "This order has goods that need special shipping, such as batteries, liquids or magnets. We will tell you the price once your parcels reach our warehouse." An order that gets the bulk rate still shows the bulk rate note.

The cart shows the same explanation under **Estimated weight**, and doesn't tell the customer that such an order can be paid once.

## Paying shipping at checkout

Customers don't choose how to pay for shipping; the checkout page decides from the order. For a smaller order, the **Shipping fee** section shows **Pay once**, and the total includes shipping to the customer's door. This is the same in the web storefront, the Zalo mini-app and the Telegram mini-app.

- **A delivery address is required:** without one, the customer can't place the order. **Add** next to **Deliver to** lets them pick or create an address, and **Change** switches to another one later.
- **The price has to be ready:** the order button stays disabled until the shipping price has been worked out.
- **What the fee covers:** the price summary shows **Shipping fee** as one figure. Opening it shows three parts that add up to that figure: seller → China warehouse, China warehouse → the warehouse in the customer's country, and that warehouse → the customer's door. Some routes can't be split this way. The summary then has two lines, one for shipping from the seller to the China warehouse and one for **Shipping to your door**.

The pay-once price is what the TMS charges for the estimated weight, the delivery address and the chosen shipping service, plus a percentage to cover estimates that turn out too low. The percentage is set per company, and admins can check and change it; see [Changing the settings](#changing-the-settings).

Shipping is paid after weighing only in these cases. The page gives the reason, and the customer can order as usual:

- the order gets the bulk rate;
- it has goods that need special shipping;
- there is no shipping price: for example, a product can't be estimated, the estimates aren't ready within the waiting time, the delivery address can't be found, the chosen shipping service doesn't deliver there, or the price can't be calculated at the moment. If the address or the service is the problem, the customer can try another one.

:::warning
A customer who can't add a delivery address in their own country can't place a smaller order, and can't switch to paying shipping after weighing. For example, the web storefront only takes Thai addresses for now; see [Turning it on](#turning-it-on).
:::

The checkout page offers only the shipping services available to this customer at their delivery address; see [International shipping options at checkout](./index.md#international-shipping-options-at-checkout).

For companies with this feature on, the checkout page doesn't show the China warehouse's recipient and address, even for a bulk order. Customers don't need them, and sellers still receive them with the order.

If the shipping price has changed when the customer places the order, or paying once is no longer possible, the order isn't created. The page asks the customer to check the new total before ordering.

## Payment

Shipping paid once belongs to the whole checkout and can't be split. A checkout with items from several sellers creates several orders. Paying from any one of them pays for the whole checkout, shown on the order page as **To pay for the whole checkout**. Once it is paid, the order page shows "Shipping to your door is paid".

### When staff record the payment

When a customer pays through your staff, for example by a transfer arranged on Zalo, collect the amount shown as **Due for the whole checkout**. It is the last line under **Customer pays**, in the **Order Summary** on the order's page in the dashboard, and it includes shipping to the customer's door and the other orders of the same checkout. The lines above it are:

- **Goods**, **Delivery in China (seller → warehouse)** and the order's other own amounts; see [Order amounts in the dashboard](./index.md#order-amounts-in-the-dashboard);
- **This order** and **Other orders of this checkout:** what this order comes to, and what the others come to, shown only when there are other orders;
- **Shipping to the customer's door:** when it can be split, two lines below it show the parts: China warehouse → the warehouse in the customer's country, and that warehouse → the customer's door.

**Record Payment** opens with **Amount** already set to the amount due for the whole checkout. If you change it, the page warns you how much is due, but you can still save. Check the amount first: whatever amount is recorded, every order of the checkout is marked as paid.

The amount due is rounded to the nearest unit of the currency. Vietnamese dong has no decimals, for example, so ₫84,202.4 is collected as ₫84,202.

Once the checkout is paid or cancelled, **Customer pays** still lists these amounts, and the last line becomes **Total for the whole checkout** (or **Total** when there is only one order). A paid order also shows "Shipping to the customer's door is paid", and a cancelled one shows the amounts as they were when the order was placed.

Orders that pay shipping after weighing don't have the lines for shipping to the door and the whole checkout, and **Amount** isn't filled in for them.

### Amounts in the order list

**Amount** in the dashboard's **Orders** list is what the customer pays, including shipping paid once. When a checkout has several orders, each row shows that order's own amount, without shipping to the door, and **Whole checkout** below it gives the total for the whole checkout.

## After the parcels arrive

Once the customer has paid, the rest is automatic:

1. **Waiting for every parcel:** the parcels ship together once all of them have reached the China warehouse. If some are missing, the wait is at most 7 days from the first arrival, and then the parcels that are there ship. 7 days is the default, and admins can change it; see [Changing the settings](#changing-the-settings).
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

### When a charge is added after settling

If staff add a charge to the shipment in the TMS after its shipping has been settled, your company covers it:

- **The customer doesn't pay it:** the shipment still shows as paid on the **Shipments** page, and the customer can't pay the invoice for the charge. A customer who asks for a payment code in chat is told that the invoice has already been paid.
- **Staff handle it in the TMS:** the charge isn't settled automatically, so staff need to record its payment in the TMS. See [Payments](/guide/tms/billing/payments).
- **It counts as a shipping cost:** for 30 days after settling, the bill is read again about once a day, and the new charge is added to **Shipping bill** and **Difference** on the [Shipping costs](#checking-shipping-costs) page. Charges added after those 30 days aren't counted.

### What the customer sees

- On the **Shipments** page these parcels show as paid, without a shipping amount. The customer can't consolidate them or pay for them again.
- The customer isn't sent the message that shipping is due when parcels arrive.
- A customer who asks for a payment code for this shipping in chat is told that the invoice has already been paid.

### When a step fails

If the TMS can't be reached, for example, the step is retried automatically at intervals, without consolidating or paying twice. A shipment that keeps failing is marked **Needs attention** on the **Shipping costs** page of the dashboard, where staff can see the reason and try again. See [Shipments that need attention](#shipments-that-need-attention). If all the parcels have arrived and still aren't consolidated after a while, and that page doesn't mark the shipment, contact us.

## Cancellations and refunds

When some orders of a checkout are cancelled or refunded, shipping is priced again for the orders that are left, and the customer gets the difference back. The new price is never higher than the old one. If every order is cancelled, all of the shipping is refunded.

- **How it is refunded:** it is approved automatically and sent to the bank account the customer has saved in the storefront. An **International shipping** entry appears under **Refund Requests** on the order's page in the dashboard.
- **When the payout fails:** staff handle it as they do for a return; see [When the refund can't be paid automatically](./returns.md#when-the-refund-cant-be-paid-automatically).
- **Orders already consolidated for shipping:** refunding one later doesn't refund any shipping, because it has been spent.

## Checking shipping costs

**Shipping & Billing → Shipping costs** compares what customers paid for shipping with their order and what the shipping came to. Only companies with this feature on have the page, and staff need permission to view Billing.

Each checkout paid once has a row with its orders, customer and consolidated waybills, and:

| Column | Meaning |
|---|---|
| **Estimated** | The weight the shipping was priced on at checkout |
| **Weighed** | What the parcels in settled shipments weighed at the warehouse. Shows "-" before anything is settled, or when a parcel has no weight |
| **Customer paid** | What the customer paid for shipping. After some orders are cancelled and shipping is refunded, the new price |
| **Shipping bill** | The real TMS shipping charge for settled shipments, converted to your store's currency at the rate used at checkout |
| **Difference** | Customer paid minus the shipping bill, shown once settled. A negative amount, in red, is what your company covered |
| **Status** | **In progress**, **Settled** or **Needs attention** |

- **Filters:** filter by status, and by checkout date over the last 7, 30, 90 or 365 days. The default is 30 days.
- **Totals:** the totals above the list cover the chosen period, one block per currency. They count only settled checkouts, whatever the status filter.
- **Not listed:** a checkout that was cancelled completely before anything shipped.

If the difference is often negative, consider a higher [safety margin](#changing-the-settings).

### Shipments that need attention

When shipping the parcels or settling the bill has failed several times, the status changes to **Needs attention**. A notice at the top of the page counts these; **Show** lists only them. They stay on the list, however old, until the problem is solved.

The reason appears under the status, in English. What to do depends on it:

- **A parcel was consolidated by hand in the TMS** ("combined by hand"): a consolidation can't be undone in the TMS, so neither **Try again** nor the automatic retries can succeed. Contact us to sort out this shipment.
- **Any other reason**, such as the TMS not having billed the shipping ("has not billed"): deal with the cause, then press **Try again**. It is normally tried again within 5 minutes. Without that, it is still tried again automatically every few hours. If you aren't sure what to do, contact us.

## Changing the settings

Admins can change these under **Settings → One-time payment**. The tab appears only for companies with this feature on; contact us to turn the feature itself on or off.

| Setting | Default | Allowed values | What it does |
|---|---|---|---|
| **Weight limit (kg)** | 20 | Above 0, up to 1000 | A checkout estimated at this weight or more pays shipping after weighing |
| **Size limit (m³)** | 0.12 | Above 0, up to 10 | A checkout estimated at this volume or more pays shipping after weighing |
| **Safety margin (%)** | Shown on the settings page | 0 to 100 | Added to the estimated shipping price, to cover parcels that turn out heavier |
| **Wait for an estimate (seconds)** | 20 | Whole number, 0 to 120 | How long checkout waits for a product's estimate before it offers only paying after weighing |
| **Wait for late parcels (days)** | 7 | Whole number, 1 to 60 | The longest wait from the first arrival before the parcels that are there ship |

Every field is required, and an empty or out-of-range value can't be saved. Changes don't affect shipping that has already been paid, or the deadline of a shipment that already has parcels waiting for the rest.

