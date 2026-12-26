---
id: rate-cards
title: Rate cards
sidebar_position: 2
---

# Rate cards

**Billing → Rate Cards** defines what your services charge. Every amount on every
consignment starts here.

## The list

**Search rate cards** finds them by name, and there's a **Filter by service** beside it.

## Creating one

Click **New Rate Card** and set a name, the service it belongs to, and the pricing rules.

Rate cards attach to **services** — which card a service uses is configured on the
service; see the services page in the settings chapter.

<Staging source="tms#464">

### The rate card's name

You can edit **Rate Card Name** both when you create a rate card and when you edit one. Billing
lines show this name, so pick one that is easy to recognise.

- **New rate card:** leave the name alone and it is filled in from your selections (service,
  route, customer type, billing unit and so on), and follows them as they change. Once you type
  a name, it stays as you typed it. Clear the field and leave it, and the card is named
  automatically again.
- **Existing rate card:** the name stays as it is, even if you change the service, route or
  billing unit. If it no longer fits, correct it at the top of the form.

</Staging>

<Staging source="tms#463">

### Charging the actual weight only

When **Billing Unit** is **Weight (kg)**, a rate card charges the larger of the actual weight
and the volumetric weight by default. To charge by actual weight alone, turn on **Charge
actual weight only** in the form. The volumetric weight then no longer affects what this card
charges.

- It is off by default, so prices on existing rate cards don't change.
- Shipping fee quotes and billing both follow the setting.
- When it's on, the list shows **Actual weight only** under the card's price.
- Other billing units don't have this switch.

:::note[Services split into weight bands]
The switch changes the weight that is charged, not which service is selected. If a service's
selection conditions use the chargeable weight, the band is still picked by the larger of the
two weights. To pick the band by actual weight as well, change the conditions to use the
actual weight.
:::

</Staging>

## Changing prices carefully

Change a rate card and billing generated **afterwards** uses the new price.
**Existing billing is not recalculated.**

So the right order for a price change is:

1. settle the billing that should go out at the old price;
2. change the rate card;
3. later goods price at the new rate.

## Deleting

Rate cards can be deleted. Check no service still uses one first, or that service can no
longer price its goods.

## Permissions

Changing rate cards needs the separate **Rate Cards** permission. Someone with billing
access can read billing and raise invoices without being able to touch pricing.
