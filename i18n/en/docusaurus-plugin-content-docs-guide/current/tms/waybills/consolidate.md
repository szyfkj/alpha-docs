---
id: consolidate
title: Consolidating waybills
sidebar_position: 6
---

# Consolidating waybills

Several small consignments from one customer heading the same way can travel as one.
That's consolidation: the system creates a **master waybill**, with the originals
hanging off it.

## When you can consolidate

With two or more waybills ticked, **Consolidate Waybills** is always in the **Assign** dropdown. When the conditions aren't met it's greyed out, with the reason underneath:

- **Every selected waybill needs a service**: at least one has no service;
- **Selected waybills must have the same service**;
- **Selected waybills must have the same sender account**;
- **Selected waybills must have the same route**.

A consolidation master can be consolidated again: tick several masters (or masters and ordinary waybills) together and they become one new master, whose **Consolidated Waybills** section lists the earlier masters. The new master is billed on its own route and the earlier masters keep their charges, so where the two routes overlap, the overlap is charged twice.

Keep **Auto-generate Virtual Package** on when consolidating masters: with it off, the warehouse has to pack the earlier masters' goods into a new box.

:::tip
Filter by sender account code and service first, then select all. Much quicker than
ticking rows one at a time.
:::

Once narrowed, tick **Select All Matching**: it selects every page of the search, not just the one shown, so the whole result is consolidated (up to 1,000 waybills at a time). **Select Current Page** selects only the page shown. See [The waybill list](./list#select-current-page-and-select-all-matching).

To have received waybills consolidated automatically by rule, without ticking them, see [Consolidate waybills automatically by rule](../settings/automation#consolidate-waybills-automatically-by-rule).

## How

1. Tick waybills that meet the conditions.
2. Click **Assign → Consolidate Waybills**.
3. Enter the new master's **recipient details** — name, phone and address, all
   required. This is where the combined consignment is actually going, usually the other
   side's hub or transfer point, not the recipient of any one original.
4. If you want, fill in **External Waybill No (optional)**; see below.
5. Leave **Auto-generate Virtual Package** on (the default) or turn it off; see below.
6. Click **Consolidate**.

### External waybill number

**External Waybill No (optional)** gives the master your own number, such as one from the
customer or the warehouse:

- **Filled in:** the master's external number is `CONS-` followed by what you entered
  (surrounding spaces are trimmed; a value that already starts with `CONS-` isn't prefixed
  twice). Leg sub-waybills add `-LEG1`, `-LEG2` and so on.
- **Left empty:** a `CONS-` number is generated for you.
- **Already used by one of your organization's waybills:** you get "This external waybill
  number is already in use." and nothing is created.
- Searching the waybill list for the number you entered (without `CONS-`) finds the master.

An external waybill number only has to be unique within your organization. Another
organization's waybill with the same number (including one assigned to you)
is no conflict, and the master is created as usual.

Consolidating the same set of waybills again updates the existing draft master rather than
creating a second one. If you enter a new number that time, the master and its legs are
renamed to it.

A draft master is locked once money or a bank slip has been received for it (or for any of its
leg sub-waybills). The same set of waybills then can't be consolidated again, and the page
tells you why:

- **A slip is waiting for verification:** you can consolidate again after
  [sending the slip back](../billing/payments#verifying-a-bank-slip) or canceling the payment.
- **Money has been received, in part or in full:** you can consolidate again after refunding it.

A payment that has only been opened (a QR code, a card payment page, or a bank transfer with no
slip yet) doesn't lock the master. The warehouse can still add its packed boxes to a locked
master.

If that master has been **Canceled**, you can consolidate the same set again and get a new
master. The canceled master keeps its number, so when you leave the external number empty
the new master's number ends in `-2` (`-3` after another cancel, and so on).

### Auto-generate Virtual Package

**Auto-generate Virtual Package** is on by default: it creates one virtual package on the
master waybill that contains the packages of all selected waybills. The package's number is
the master's external number, its weight is the selected waybills' total, and its
dimensions are recorded as 0. The master has a package straight away, so you can
[add tracking events](./events) to it at once.

With it off, the master has no package until the warehouse physically consolidates the
goods and the consolidated package is created.

Until then, the master and its leg sub-waybills have no packages, so booking them with a
carrier through a [third-party integration](../settings/labels-integrations#third-party-integrations)
fails with a message that the waybill has no packages to book, instead of reporting success
without booking anything. A booking started by an [automation rule](../settings/automation)
shows that run as failed; run it again once the package exists.

**Freight before packing:** when the master's route has several legs, freight is charged on
each leg's sub-waybill. Until the warehouse packs the goods, how a leg priced per kg or per
cubic metre is billed depends on whether **Auto-generate Virtual Package** was on when you
consolidated, and on the service's **Allow estimated billing** setting (under **Settings →
Services**, when you add or edit a service).

With **Auto-generate Virtual Package** on (the default):

- **Priced per kg:** each leg is billed for the virtual package's weight, which is the selected
  waybills' total, whether **Allow estimated billing** is on or off.
- **Priced per cubic metre:** the virtual package has no dimensions, so each leg is billed for
  the selected waybills' total volume if **Allow estimated billing** is on, and for a quantity
  of 1 if it is off.

With **Auto-generate Virtual Package** off, the master has no actual weight or volume until the
goods are packed, so both kinds of pricing depend on **Allow estimated billing**:

- **On:** each leg is first billed for the selected waybills' total weight or volume.
- **Off:** each leg is billed for a quantity of 1.

When the master's packages change later, billings that haven't been paid are recalculated. Paid
billings don't change.

- **With Auto-generate Virtual Package off:** once the warehouse has created the consolidated
  package, they are recalculated from that package's actual weight and dimensions.
- **With Auto-generate Virtual Package on:** consolidating doesn't ask the warehouse to pack the
  goods, and billing stays based on the virtual package. If another package is added to the
  master later, it doesn't replace the virtual package: the weights of all packages are added
  up, so the selected waybills' weight can be billed twice. If you want the warehouse to pack
  the goods and to be billed for the packed weight, turn **Auto-generate Virtual Package** off
  when you consolidate.

For example, with two waybills of 2.5 kg and 4.2 kg, a leg billed for the total weight is
billed for 6.7 kg, or for 7 kg if the service rounds up.

Billing on the estimated weight or volume applies to newly created masters only; the leg
sub-waybills of earlier masters have no estimates.

**Volumetric weight after packing:** the master's volumetric weight is calculated from the size
of its boxes: length × width × height (cm) ÷ 6000 for each box, added up over all boxes. When
priced per kg, the master is billed for the larger of the boxes' total actual weight and total
volumetric weight, the same as in a shipping fee quote.

For example, a single box of 60 × 50 × 40 cm weighing 2.3 kg has a volumetric weight of 20 kg,
so it is billed for 20 kg.

- It is recalculated when a box is added, split or re-measured. Existing masters aren't
  recalculated by themselves; one is updated only when its boxes change.
- Boxes without dimensions, including the virtual package, don't count towards it.
- To charge by actual weight only, turn on
  [Charge actual weight only](../billing/rate-cards#charging-the-actual-weight-only) on the
  rate card.
- Ordinary waybills aren't affected: they keep the volumetric weight that was entered or sent
  through the API.

## Afterwards

- A new **master waybill** is created; planning, labelling and tracking all work against
  it;
- the originals remain, listed under **Consolidated Waybills** on the master's detail
  pane;
- to see masters without leg sub-waybills, use the **Master waybills only** filter.

**The master's route:** if a delivery route for consolidations is configured at the
station the waybills are currently at, the master takes that route. If none is, the master
keeps the route its waybills share: its detail pane shows the **Route**, it's split into
that route's legs, and [Add Tracking Event](./events) offers that route's events, which for
a cross-border route are the cross-border ones (container loading, customs and so on; see
[Cross-border waybills](./events#cross-border-waybills)).

If the waybills don't share a route either, a new master gets one of your routes by the rules
the Alpha Cargo platform has set up for your organization; if no rule matches, the master has
no route. This also applies when you consolidate through the API. If the chosen route has
several legs, leg sub-waybills are created and freight is charged on each leg.

<Staging source="tms#266">

When the master waybill's status moves on, the originals take the same status, so filtering and counting by status in the waybill list use the new status instead of the one they had when they were consolidated.

- When the master is **Canceled**, the originals aren't canceled with it, and an original that was already canceled stays as it is.
- The originals don't get tracking events of their own for this, so no [automation rule](../settings/automation) callbacks are sent for them. The master's tracking events still show in the originals' detail pane.
- Waybills consolidated earlier are brought up to date too: each original takes the master's current status, unless the original has a tracking event newer than the master's, in which case it keeps its own status.

</Staging>

<Staging source="tms#269">

The master's tracking events also show on each original waybill: in its
[tracking timeline](./detail#the-tracking-timeline), on the public tracking page and in the
tracking API, merged with the original's own events by time.

</Staging>

:::warning
Consolidation can't be undone. Check the list and the recipient details first.
:::
