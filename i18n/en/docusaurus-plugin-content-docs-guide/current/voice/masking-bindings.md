---
id: masking-bindings
title: Masking bindings (API)
sidebar_position: 2
staging: voice#29
---

# Masking bindings (API)

A masking binding lets the person handling a piece of work in your system (a delivery system,
say), called the **handler** below (a dispatcher, for example), talk to one outside party (a
recipient, a driver, a warehouse…) from **their own ordinary phones**, without either side
seeing the other's real number.

- Your system asks for a binding for a piece of work and a party, and gets a **proxy number**.
- The handler dials the proxy number from their own phone, and the call goes to the party.
- The party calls the same proxy number back, and it rings the handler's phone.
- Every call is recorded, and transcribed when your plan includes transcription. Your system
  reads the calls, recordings and transcripts back through the API.

## Before you start

- The tenant's plan needs number masking (and transcription, for transcripts).
- On the **Numbers** page, at least one number must be assigned to the **Masking pool**. One
  proxy number serves many pieces of work at once, so a handful is usually enough (see "How many
  numbers you need" below).
- The API is called server to server. Every request carries two headers:

```
x-tenant-id: <your tenant ID>
x-tenant-api-secret: <Tenant API Secret>
```

The Tenant API Secret is generated under **Settings** → **Rotate secret** and shown only once.
Keep it on your server, never in a phone app or a web page. If you don't have your tenant ID,
contact us.

## Create or renew a binding

`POST /api/masking/bindings`

```json
{
  "external_ref": "delivery-1001",
  "party": { "e164": "+66890000001", "role": "recipient" },
  "agent": { "e164": "+66810000001", "ref": "dispatcher-07" },
  "language": "th",
  "announce_recording": true,
  "ttl_minutes": 1440,
  "dial": true
}
```

| Field | Meaning |
|---|---|
| `external_ref` | Required. Your system's id for the piece of work, up to 200 characters. Calls are read back by it. |
| `party.e164` | Required. The party's number in E.164 format (`+66…`). |
| `party.role` | What the party is to the work: any label, up to 40 characters, default `customer`. |
| `agent.e164` | Required. The handler's own phone: they dial from it, and the party's calls ring it. It can't be the party's number. |
| `agent.ref` | Your system's id for the handler; it comes back on each call. |
| `language` | The language spoken on the calls, for transcription: `th`, `zh` or `en`. Without it, the number's language is used, then the tenant's default. |
| `announce_recording` | When `true`, the party hears that the call is recorded (in Thai, Chinese or English) before it connects. Off by default. |
| `ttl_minutes` | How long the binding lives, counted from this request: 5 to 43200 (30 days), default a day. |
| `dial` | Set to `true` when the handler is about to call this party; see "When the handler dials" below. |

The answer is `{ "id", "proxy_e164", "expires_at", "created" }`: status 201 when the binding is
new, 200 when the piece of work already had a live binding for this party. The handler dials
`proxy_e164`.

Asking again for the same piece of work and party **renews** the binding and takes the handler,
language and recording notice of the new request. So ask each time a handler is about to dial and
whenever the work changes hands, and **always use the `proxy_e164` of the latest answer**: after a
handover the binding can move to another proxy number, and the answer is then 201 with the new
number.

| Status | When |
|---|---|
| 400 | A field is invalid, or the party and the handler are the same number |
| 401 | The headers are missing or wrong |
| 402 | The plan doesn't include number masking |
| 409, `code` `no_masking_number` | Every number in the masking pool already carries this party; add numbers |

## Close bindings

`DELETE /api/masking/bindings?external_ref=delivery-1001`

Call it when the work is done: its bindings stop connecting calls. Add `&party_e164=…`
(URL-encoded) to close one party's binding only. The answer is `{ "closed": <count> }`. Calls
already made stay readable. A binding that expires without being renewed is closed as well.

## Read calls back

`GET /api/masking/calls?updated_since=<cursor>&external_ref=<id>&limit=50`

All three parameters are optional; `limit` is 1 to 200, default 50. The answer is
`{ "calls", "next_cursor", "has_more" }`, oldest change first.

A call **comes back each time** its status, recording, transcript or a translation changes,
because the recording and the transcript finish at different times. Poll on a schedule: keep
`next_cursor`, send it back URL-encoded as `updated_since` next time, and update your record by
`id`. When `has_more` is `true`, fetch the next page right away.

```json
{
  "id": "…",
  "external_ref": "delivery-1001",
  "binding_id": "…",
  "party_role": "recipient",
  "agent_ref": "dispatcher-07",
  "initiated_by": "agent",
  "status": "completed",
  "started_at": "…",
  "answered_at": "…",
  "ended_at": "…",
  "duration_seconds": 42,
  "recording": { "status": "downloaded", "duration_seconds": 42, "url": "https://…" },
  "transcript": {
    "status": "final",
    "language": "th",
    "segments": [
      { "speaker": "agent", "text": "…" },
      { "speaker": "party", "text": "…" }
    ],
    "translations": { "zh": "…", "en": "…" }
  },
  "updated_at": "…"
}
```

- `initiated_by`: `agent` when the handler dialled, `party` when the party called back.
- `status`: `ringing`, `in_progress`, `completed`, `busy`, `no_answer`, `failed` or `canceled`.
- `agent_ref` is the handler the call was made with. A handover doesn't change earlier calls.
- `recording` is `null` until the audio is stored; its `url` is a link valid for 15 minutes.
- `transcript` is `null` when the plan has no transcription or nobody spoke; `translations` is
  the whole call's text, present when the plan includes translation.
- No phone numbers are in it: your system already has them.

To play a recording later, `GET /api/masking/calls/{id}` returns the same call with a fresh
recording link. Another tenant's call answers 404.

## Who dials decides where the call goes

One proxy number carries many bindings at once, and **who is calling** decides which one a call
belongs to:

- **The party calls:** the call rings the handler of that party's binding.
- **The handler calls:** the call goes to the party they asked for with `dial: true` in the last
  10 minutes; otherwise to their only party on that number. A handler with several parties on
  the number and no recent request hears a busy tone: the call is never put through to a guess.
- **Anyone else calls:** they hear that the number is not in service.

A phone number has one role per proxy number: it can't be the party of two bindings, or the
party of one binding and the handler of another. When needed, the API puts a binding on another
proxy number, which is why you always use the latest `proxy_e164`.

## When the handler dials

Before the handler calls a party, ask for the binding with `dial: true`, then dial the
`proxy_e164` it returns. The call then goes to that party even if the handler has several
parties on the same number. New bindings go to a proxy number the handler isn't using yet where
possible, so with enough numbers, calling back from the phone's call log works too.

## How many numbers you need

- The masking pool needs at least as many numbers as **the most open pieces of work one party's
  phone number is in at once** (a recipient with three open deliveries needs three numbers).
  Short of that, the API answers 409 `no_masking_number`.
- For handlers to call back straight from their call log, it should also have at least as many
  numbers as **the most parties one handler has open at once**.
