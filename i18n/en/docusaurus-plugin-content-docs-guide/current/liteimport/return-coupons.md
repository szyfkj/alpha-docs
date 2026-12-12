---
id: return-coupons
title: Frequent shipper return coupons
sidebar_position: 6
staging: liteimport#163
---

# Frequent shipper return coupons

Return coupons reward customers for shipping every month. Each time a customer pays a shipping invoice, they automatically get a return coupon. It comes off their next shipping payment automatically. The more consecutive months they ship, the larger the coupon.

## Rules

- **Issued automatically**: when a shipping invoice the customer created in the store is paid, the customer automatically gets one return coupon, with nothing to claim. Each invoice issues one coupon.
- **Amount by consecutive months**: the amount depends on how many consecutive calendar months, up to this payment, have a paid shipment: 1 month, 2 consecutive months, and 3+ consecutive months each have their own amount. A calendar month without a paid shipment resets the count.
- **Validity**: a return coupon's validity starts at the payment. It lapses when it expires.
- **Applied automatically**: at the customer's next shipping payment, one return coupon is used automatically. If they hold several, the one that takes the most off is used; among equals, the one that expires first. One per payment.
- **Order of discounts**: the coupon the customer chose comes off first, then the return coupon, then points. A return coupon is used whole: when it's worth more than what is left to pay, no change is given.
- **Refunds**: when an invoice is refunded, the return coupon it issued is revoked if it's still unused. A coupon already used is not affected. The refunded invoice also stops counting toward consecutive months.

Return coupons don't appear in the coupon list on the **Coupons** page, and customers can't pick one by hand the way they pick an ordinary coupon.

## Setting the rule

The rule is set per company, and needs the coupons feature turned on for the company. Open **Coupons** in the menu and click the **Frequent shipper return coupon** bar at the top of the page to expand it. The badge next to the title shows **On** or **Off**.

- **Issue return coupons**: tick it to start issuing return coupons. Untick it to stop issuing new ones; coupons customers already hold can still be used.
- **Currency**: the currency of the coupon amounts. When an invoice is in another currency, the coupon is converted at the exchange rate when it's applied.
- **1 month**, **2 consecutive months**, **3+ consecutive months**: the three coupon amounts. An amount of 0 issues no coupon for that tier.
- **Valid for (days)**: how many days a return coupon is valid after it's issued; at least 1.
- **Remind before expiry (days)**: how many days before expiry the customer is reminded.
- **Time zone for months**: calendar months are counted in this time zone. Enter an IANA name such as `Asia/Bangkok` (the default). For example, a payment at 03:00 on 1 March Bangkok time counts in March, though in UTC it's still the end of February.

Click **Save**; **Saved** appears when it takes effect. A rule change only affects coupons issued afterwards: the amount and expiry of coupons customers already hold don't change.

## Example

With 1 month at 20 THB, 2 consecutive months at 30 THB, 3+ consecutive months at 50 THB, valid for 45 days:

1. A customer pays for a shipment in January and gets a 20 THB return coupon.
2. They pay for another in February: if the January coupon is still valid, 20 THB comes off automatically. After paying, they get a 30 THB return coupon.
3. They pay again in March and get a 50 THB return coupon. As long as they ship every month, each coupon is 50 THB.
4. If they don't ship in April, the count starts over when they pay in May, and they get a 20 THB return coupon.

## Current limitations

- The store doesn't show customers a return coupon description or progress screen yet. The coupon comes off automatically at payment and is part of the invoice's discount.
- **Remind before expiry (days)** can be set and saved, but reminders are not sent to customers yet.
