---
id: automation
title: Automation rules
sidebar_position: 4
---

# Automation rules

**Settings → Automation** makes the system do something when something else happens. The
common use is **pushing delivery events into your own system**.

## What a rule is made of

```mermaid
flowchart LR
    t["Trigger<br/>when it runs"] --> c["Conditions<br/>whether it runs"] --> a["Action<br/>what it does"]
```

### Trigger

The event that fires the rule.

### Conditions

Optional. With none, the page states plainly: "**No Condition is appliable** — this will
be called automatically when the trigger event occurs."

With conditions, **all of them must match**. The usual ones are:

- **Service Areas** — only goods in certain zones;
- **Event Types** — only certain statuses.

### Actions

Pick an **Action Type**. A rule can carry several actions, numbered in order.

The common one is an **HTTP webhook**: when the event fires, the system POSTs the data to
an address you supply.

The HTTP webhook's method list offers POST, PUT, PATCH, GET and **DELETE**.
With DELETE the system sends the same data and signature as with POST, which suits asking
the other end to undo something, such as cancelling its order when a waybill is cancelled.
For ordinary event pushes, keep using POST.

## Consolidate waybills automatically by rule

A rule can put each received waybill that meets your conditions into a draft
[consolidated master](../waybills/consolidate), so you don't have to tick and consolidate
them by hand:

1. Under **Settings → Automation**, add a rule with the **Waybill Received** trigger and an
   **HTTP Webhook** action.
2. Set **Webhook URL** to your TMS address followed by `/api/waybills/auto-consolidate`, and
   **HTTP Method** to `POST`.
3. Put the consolidation parameters in **Request Body Template (Optional)**, for example:

```json
{
  "match_waybill_service_ids": ["<service ID>"],
  "match_waybill_subcontractor_id": "<subcontractor organization ID>",
  "match_route_id": "<route ID>",
  "consolidated_service_id": "<master's service ID>",
  "consolidated_route_id": "<master's route ID>"
}
```

| Parameter | Required | Meaning |
|---|---|---|
| `match_waybill_service_ids` | Yes | The waybill's service must be one of these |
| `match_waybill_subcontractor_id` | No | The waybill itself, or any of its leg sub-waybills, is [assigned to](../waybills/subcontract) this subcontractor. For example, when a waybill's last leg is handed to a courier, enter that courier |
| `match_route_id` | No | The waybill's route must be this one |
| `consolidated_service_id` | Yes | The master's service. It doesn't have to be in `match_waybill_service_ids`; the master is billed with this service's rate cards |
| `consolidated_route_id` | Yes | The master's route. The master's sender is the start station of the route's first leg, and its recipient the end station of the last leg |

Optional parameters you don't use can be left out or left empty (`""`). To find a service or
route ID, open its edit dialog under **Settings → Services** or **Settings → Routes**: it's
the value after `edit=` in the browser's address bar. For the subcontractor, enter the ID of
its organization, not the ID in the subcontractor's detail page address.

When the rule fires:

- If the waybill matches and there is a master made with the **same parameters** that is
  still a **Draft**, the waybill joins the newest one. The master gets one more package,
  holding all of the waybill's packages and weighing what the waybill weighs; its service,
  route, sender and recipient don't change.
- If there's no such draft master, a new one is created, with an `auto-consolidate:` tag and
  no sender account. So once a master leaves Draft, the next matching waybill starts a new
  master.
- If the waybill doesn't match, nothing happens.

<Staging source="tms#479">

A draft master takes no more waybills once money has been received for it (or for any of its
leg sub-waybills), or while a bank slip is waiting for verification: the next matching waybill
starts a new master, which later ones join. A payment that has only been opened, with no money
received and no slip uploaded, doesn't stop waybills from joining.

</Staging>

When you test with **Fire Now**, `action` in the response is the outcome: `created` (a new
master), `appended` (added to an existing master) or `skipped` (not consolidated). With
`skipped`, `reason` says why:

| `reason` | Meaning |
|---|---|
| `service_mismatch` | The waybill's service isn't in `match_waybill_service_ids` |
| `route_mismatch` | The waybill's route isn't `match_route_id` |
| `subcontractor_mismatch` | Neither the waybill nor its leg sub-waybills are assigned to that subcontractor |
| `already_consolidated` | The waybill is already in a master |
| `leg_sub_waybill` | It's a leg sub-waybill; only whole waybills are consolidated |
| `consolidated_master` | It's a consolidated master itself |
| `no_packages` | The waybill has no packages |
| `waybill_canceled` | The waybill is canceled |

A missing or malformed parameter, a service or route that isn't your organization's, or a
route whose first leg has no start station or last leg no end station returns 400; an
unknown waybill returns 404.

<Staging source="tms#476">

A waybill that can't be consolidated again, because its existing consolidated master is no
longer a draft (a canceled one doesn't count) or has paid billings, also returns 400, with the
reason in `error`. This used to return 500. A waybill skipped with `already_consolidated` isn't
affected: it's still `skipped`.

</Staging>

The trigger can also be **Delivery Event Created**: when a delivery event (such as picked up or
delivered) occurs, the waybill the event belongs to is consolidated, with the same parameters and
results as above.

### Consolidating once paid: multi-leg waybills and masters

The trigger can also be **Waybill Paid**, so a waybill is consolidated only once it's paid.
Two things to know:

- **Multi-leg waybills**: a waybill on a multi-leg route is billed for transport on its leg
  sub-waybills (`-0`, `-1`, …), so the payment events come from the legs, not from the
  waybill. Once every billing of the waybill and all its legs (canceled ones aside) is
  paid, a leg's event consolidates the waybill it belongs to, and the `waybill` in the
  response is that waybill. Until then the leg is still skipped with `leg_sub_waybill`.
- **Consolidated masters**: a master can itself go into a new master, whole: the new master
  gets one package holding all of the old master's packages. Only a master made by the
  **same rule** is skipped, with `consolidated_master`. Otherwise a rule that consolidates
  into the same service and route would wrap each new master again once it's paid.

### With Alpha WMS: the warehouse consolidates the packages

If you've connected **Alpha WMS** under **Settings → Integrations**, auto-consolidation has
the warehouse consolidate the packages, and the master no longer gets a package holding all
of the waybill's packages:

- **A new master**: before answering, the system asks Alpha WMS to consolidate the waybill's
  packages, even when there's only one. The master starts with no packages; the warehouse
  adds the consolidated package to it once it's done. If the warehouse refuses or can't be
  reached, the new master is canceled and the call fails.
- **Joining an existing master**: the waybill's packages are first added to that master's
  consolidation in the warehouse, then the waybill joins the master. If the warehouse's
  consolidation is already closed (completed, canceled or being sealed), the waybill doesn't
  join; it starts a new master instead (`action` is `created`), which later matching waybills
  join. Any other refusal from the warehouse (packages not in the warehouse, already
  consolidated or shipped), or no answer, fails the call and the waybill isn't added.
- **Masters made before this** (they already have a package holding all of a waybill's
  packages): unchanged, each joining waybill adds a package, and the warehouse isn't told.

A warehouse failure returns 500, with the warehouse's reply in `error`. Organizations without
Alpha WMS aren't affected and consolidate as described above.

## Testing your webhook

While editing a rule you can **fire it once** to see whether the other end receives it.
An empty response reports "**Empty response body**" — usually fine, meaning they received
it and returned nothing.

Test payloads must be JSON objects, or you get "**Payload must be a JSON object**".

## Enabling and disabling

Rules can be switched on and off at any time, confirmed with "Automation rule
enabled/disabled". Disable rules you aren't using rather than deleting them — you won't
have to rebuild them later.

## Ship from the warehouse once a waybill is paid (Alpha WMS)

If you've connected **Alpha WMS** under **Settings → Integrations**, a rule can ask the
warehouse to ship a waybill out as soon as it's paid, with no integration code of your own:

1. Under **Settings → Integrations → Alpha WMS**, fill in **Base URL**, **API Key** and
   **API Secret**. **Default Warehouse ID** is optional; when set, it's the warehouse to ship
   from by default.
2. Under **Settings → Automation**, add a rule with the **Waybill Paid** trigger and an
   **HTTP Webhook** action.
3. Set **Webhook URL** to your TMS address followed by
   `/api/integrations/alpha-wms/outbound`, and **Method** to `POST`.
4. To pick the warehouse, put `{"warehouse_id": "<WMS warehouse ID>"}` in **Request Body
   Template (Optional)**. Leave it empty to use the **Default Warehouse ID**.

When the rule fires, the system sends every package number of the waybill to Alpha WMS and
asks it to ship them from that warehouse, with the waybill number attached so the warehouse
can match them up.

When you test with **Fire Now**, `wms_status` and `wms_response` in the response are the
warehouse's reply:

| Result | Meaning |
|---|---|
| 200 | The warehouse accepted the outbound request |
| 502 | The warehouse refused it; `wms_status` and `wms_response` hold its status code and reply |
| 500 | Nothing was sent: the waybill doesn't exist, the Alpha WMS integration isn't set up, the waybill has no packages, or there's no warehouse in the template and no **Default Warehouse ID** |

## Have the warehouse consolidate once a master is paid (Alpha WMS)

When you consolidate waybills through the API (`POST /api/waybills/consolidated-waybills`), a
new parameter, `request_wms_consolidation`, decides when Alpha WMS is asked to consolidate the
master's packages:

- Not sent, or `false` (the default): the master is only created in the TMS and **the
  warehouse isn't told**.
- `true`: the warehouse is asked right after the master is created, as before.

Consolidating by hand in the TMS (**Assign → Consolidate Waybills**) is unchanged: it still asks
the warehouse at once.

:::warning
Masters consolidated through the API used to ask the warehouse straight away. Without the
parameter they no longer do: an organization that uses Alpha WMS and consolidates through the
API should either send `"request_wms_consolidation": true` or add the rule below, which asks
the warehouse once the master is paid.
:::

To have the warehouse consolidate once the master is paid:

1. Under **Settings → Integrations → Alpha WMS**, fill in **Base URL**, **API Key** and
   **API Secret**.
2. Under **Settings → Automation**, add a rule with the **Waybill Paid** trigger and an
   **HTTP Webhook** action.
3. Set **Webhook URL** to your TMS address followed by
   `/api/integrations/alpha-wms/consolidate`, and **Method** to `POST`. Leave **Request Body
   Template (Optional)** empty.

The rule fires for every paid waybill, but only a consolidated master is sent to the warehouse;
other waybills are skipped. The TMS doesn't remember whether the warehouse was already asked: a
master created with `true`, or a retried webhook, asks again, and the warehouse decides whether
to refuse the repeat.

What **Fire Now** returns:

| Result | Meaning |
|---|---|
| 200, `action` is `requested` | The warehouse accepted the request; `wms_status` and `wms_response` hold its reply |
| 200, `action` is `skipped` | The waybill isn't a consolidated master, so the warehouse wasn't told; `reason` says why |
| 400 | A package in the master has been asked back; take it out of the master first |
| 502 | The warehouse refused it; `wms_status` and `wms_response` hold its status code and reply |
| 500 | Nothing was sent: the master has no linked waybills or packages, the Alpha WMS integration isn't set up, or the warehouse can't be reached |

### Masters on a multi-leg route

When a master's route has more than one leg, its freight is billed on the leg sub-waybills, so
**Waybill Paid** fires when a leg sub-waybill is paid, not for the master itself. When the rule
gets a leg's event, it first checks whether the master and all its leg sub-waybills are paid:

- All paid: the warehouse is asked to consolidate the **master's** packages, and the response
  is the same as for a paid master.
- Not all paid yet: it answers 200 with `action` `skipped`, and `reason` says the master isn't
  fully paid yet. The warehouse isn't told.

Masters with no route or a one-leg route, and ordinary waybills, behave as above.

Once all the legs are paid, only the event of the leg paid **last** asks the warehouse to
consolidate. The other legs' events answer 200 with `action` `skipped`, and `reason` says
another leg's payment asks the warehouse. This holds whatever order the legs are paid in, so
each master is sent to the warehouse once and gets one picking task. When several legs are paid
at the same moment (on one invoice, say), the first leg's event asks.

A master's own add-on service charges are billed on the master, so paying them fires **Waybill Paid**
for the master itself. That event is handled like a leg's: while the master and its legs aren't
all paid, it answers 200 with `action` `skipped`, and `reason` says the legs aren't fully paid
yet. Once they're all paid but a leg was paid last, it's `skipped` too, and that leg's event
asks the warehouse. Only when the master's payment is the last one does its event ask.

## Technical detail

The payload format, retry behaviour and how to receive it in code are in the
[Developer Guide's webhook chapter](/tms/webhooks).

:::note
Webhooks are configured here and nowhere else — **there is no subscription API**. That's
by design.
:::
