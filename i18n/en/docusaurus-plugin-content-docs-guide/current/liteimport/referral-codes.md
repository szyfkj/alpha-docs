---
id: referral-codes
title: Referral codes and commissions
sidebar_position: 4
---

# Referral codes and commissions

Each affiliate can have one or more referral codes. Once a customer signs up with a
referral code, each of their orders earns that affiliate a commission.

## Adding a referral code

In **Affiliates**, open an affiliate and click **Add Code** under **Referral Codes**:

- **Code**: 3–20 characters, using only letters, numbers, hyphens and underscores,
  e.g. `PARTNER10`.
- **Commission type**: **Percentage** or **Fixed Amount**.
- **Commission**: what the affiliate earns per order. A percentage is taken of the
  order total; a fixed amount is in the **company's default currency**. If the default
  currency is Vietnamese dong, `20000` means 20,000 VND per order. A company with no
  default currency set uses Thai baht.
- **Linked Coupon**: the customer's discount for using the code comes from the coupon
  you pick here; with **None**, the customer gets no discount.

Click **Create** to save.

The company's default currency is set in **Settings → Company → Company Information →
Default Currency**. Changing it affects only codes created afterwards; existing codes
and their commissions keep the currency they were created with.

### Generating codes in bulk

To give an affiliate a batch of codes at once, click **Add Code** and switch from
**Single code** to **Generate codes**:

- **Code length**: 3–20, 3 by default.
- **Number of codes**: 1–100, 10 by default.
- **Commission type**, **Commission** and **Linked Coupon** work as for a single code;
  every code in the batch gets the same settings.

Click **Generate** to create that many random codes of letters A–Z and digits 0–9,
e.g. `BAM` or `V6L`. They appear in the referral code list.

- Codes your company already uses as a referral code or a coupon code are skipped, so
  a code a customer sends in chat can't be mistaken for another.
- All-digit codes (e.g. `100`) are skipped too: in chat, a number reads more like a
  quantity or an amount.
- If not enough unused codes of that length are left, none are created and the form
  asks you to use a longer length or fewer codes.

### Searching for the coupon to link

**Linked Coupon** can be searched wherever you set it: when you add, generate or edit
codes, one or several at a time. Open it and type part of the coupon's code or name. It
lists active coupons only, up to 20 at a time, each with its discount, e.g.
`SAVE10 — New customers (10%)`. If you don't see the coupon you want, type more.

## Changing several codes at once

Each row of the referral code list has a checkbox, and the one in the header selects
all codes. Once codes are selected, a bar above the list shows how many and offers:

- **Edit**: opens a window titled "Edit N referral codes" to change the **Commission
  Type** and **Commission**, **Max Uses**, **Valid Until** or **Linked Coupon** of every
  selected code. Every field starts as **Keep current** (or blank) each time the window
  opens; only the fields you fill in change, and the others keep each code's own value.
  Commission type and commission change together: set both, or the form asks you to. A
  fixed amount is in each code's own currency. Under **Linked Coupon**, pick a coupon to
  link it or **None** to unlink it. Click **Apply** to save, or **Cancel** to close the
  window; it can't be closed while the change is being saved.
- **Activate** / **Deactivate**: switch every selected code on or off.
- **Delete**: after you confirm, deletes the selected codes that have never been used.
  Codes that have already referred a customer or earned a commission are the
  affiliate's history: they are kept, and the page names them. Deactivate those
  instead.

Click **Clear selection** to deselect.

<Staging source="liteimport#283">

## Affiliate links

Affiliates can share a link of their own. A customer who opens it and then signs up or
orders is credited to that affiliate, without entering a code.

There are two kinds of link:

- **Shop link**: opens the shop's home page and looks like
  `https://<shop domain>/r/PARTNER10`. The affiliate signs in to the shop and opens
  **Affiliate** under **Me**. Each usable code has its link below it, with a
  copy button. Codes that are inactive, expired or used up show no link.
- **Product link**: opens one product. The affiliate signs in, opens the product, taps
  the share button and then **Copy my link**. If they have several usable codes, the
  newest one is used. In the web shop, **Share to Facebook** shares the affiliate's own
  link too.

The Telegram mini app has no affiliate links: its share button copies the ordinary
product link.

### When a customer is credited to the affiliate

- **New customers** are credited when they sign up in the same browser within 30 days of
  opening the link.
- **Existing customers with no affiliate yet** are credited when they place an order in
  the same browser within 30 days of opening the link. That order already earns a
  commission.
- If a customer opens links from several affiliates, the last working link counts.
- A customer has one affiliate, for good. Opening someone else's link later changes
  nothing.
- Affiliates can't refer themselves.
- If the code doesn't exist, or is inactive, expired or used up, the link still opens the
  shop or the product, but nobody is credited. The code must also still be usable when
  the customer signs up or orders.

### Codes without a linked coupon

A customer who claims a code that has no linked coupon sees **Code accepted** and is
credited to the affiliate.

A customer credited through a link can still claim the coupon linked to that same code.

</Staging>

<Staging source="liteimport#284">

## Accounts affiliates post on

Affiliates can add the social media accounts they post on in the shop, so that your
marketing system can plan suitable posts for each one. This is available in the web shop
and the Zalo mini app, not in the Telegram mini app. Affiliates see it only if your
company has both the affiliates and the [account pages](./account-pages.md) features
turned on.

The affiliate signs in to the shop, opens **Affiliate** under **Me**, then taps
**Your accounts**:

- **Add an account**: paste the full link to their own profile page and tap **Add**.
  TikTok, Facebook, Instagram, Threads, X, YouTube and other platforms are supported; the
  platform and account name are read from the link.
- **Remove an account**: tap **Remove** next to it and confirm. No more posts are planned
  for that account.

Limits when adding an account:

- Only a link to an account's own page works. Links to a post or a group, and short share
  links, are refused with an explanation.
- Within a shop, an account belongs to one affiliate at a time. If someone else has already
  added it, the page asks the affiliate to contact the shop; it can be added once the other
  affiliate has removed it.
- Each affiliate can have up to 30 accounts. At the limit, they need to remove one first.

Nothing checks that an account really belongs to the affiliate who added it, so verify it
yourself where it matters.

</Staging>

<Staging source="liteimport#285">

## Posts prepared for affiliates

Your marketing system can prepare posts for affiliates. In the shop, the affiliate copies
the text, saves the pictures or video, publishes the post themselves and reports back. The
conditions are the same as for **Your accounts**: your company needs both the affiliates
and the [account pages](./account-pages.md) features, and it works in the web shop and the
Zalo mini app, not in the Telegram mini app. Posts come only from the marketing system, so
the list stays empty until it sends some.

The affiliate signs in to the shop and opens **Affiliate** under **Me**. The **Posts** tab
comes first, and **Your accounts** is on it too. The list has three parts:

- **To post now**: posts whose time has come, marked **Not posted yet** or **You reported a
  problem**.
- **Coming up**: posts for later. They show only the date, the place and the title, and
  can't be opened yet.
- **Posted**: posts the affiliate has given a link for. Tap the title to open the published
  post.

### Publishing a post

At the top of an opened post, **Post in** names the account or group it is for, sometimes
with a note. Below it are the steps, without those that don't apply:

1. **Text**: the affiliate can put it in their own words, then tap **Copy the text**. The
   changes aren't saved: the original text is back after leaving the page.
2. **Picture** or **Video**: tap **Save the picture** or **Save the video**.
3. **Your link**: the affiliate's own link, and where to put it: at the end of the post, on
   their profile, or in a private message when someone asks. For a profile link, their code
   is shown too, to write in the text if they can't add a link yet. Affiliates without a
   usable referral code don't see this step.
4. **Turn on the ad label**: a reminder to turn on the platform's ad or paid partnership
   label, with instructions for TikTok, Instagram, X and YouTube.
5. **Tell us it is posted**: paste the link of the published post and tap **I have posted
   it**. If it isn't the link of a post on that platform, the page asks for the right one.

Only the form of the link is checked. Nothing opens it to compare the content, so look at
the post yourself where it matters. A link can't be changed once it is sent.

### When a post can't be published

The affiliate taps **Can't post it?** and picks a reason: **It was not approved, or was
taken down**, **I can't get into the account or group**, **The content is wrong** or **I
have no time for it**. If they publish it later after all, they can still open the post and
send the link.

The marketing system reads the links and reasons. The Liteimport dashboard doesn't show
them.

### When posts disappear

- A post past its last day leaves the list. An affiliate who already has it open can still
  send the link.
- Posts the marketing system takes back, and posts for an account the affiliate has
  removed, are no longer shown. Opening one says **This post is no longer needed**.
- Published posts stay under **Posted**.

</Staging>

<Staging source="liteimport#288">

### Reminding affiliates to publish

When affiliates have posts to publish and haven't answered, the marketing system can remind
them. A reminded affiliate sees one line above the list on the **Posts** tab: **Posts are
waiting for you to publish.** No message is sent, so they see it only when they open that
page.

- The line goes away once the affiliate answers any post, with a link or with a reason why
  they can't post it.
- Without an answer, it goes away 3 days after the last reminder. If the marketing system
  reminds them again, the 3 days start over.
- It shows only while a post under **To post now** is still marked **Not posted yet**. Posts
  under **Coming up** and posts marked **You reported a problem** don't count.

</Staging>

<Staging source="liteimport#286">

## Visits to affiliate links

Visits to affiliates' links are counted, for shop links and product links alike:

- A browser that opens the same affiliate's links several times in a day counts once.
- Social apps and search engines that open a link to show its preview aren't counted.
- Visits aren't counted when the code doesn't exist, or is inactive, expired or used up.

In a prepared post, a link meant for the end of the post or a private message ends in
`?p=…`, e.g. `https://<shop domain>/r/PARTNER10?p=1a2b3c4d`, so that its visits count for
that post. Ask affiliates to copy the whole link. Without that ending the link still works
and the visit still counts for the affiliate, but not for the post. A link for the
affiliate's profile serves all their posts, so it doesn't have the ending.

The marketing system can read each affiliate's link visits, the paid orders of the
customers they referred and the commission, as well as the link visits of each prepared
post. None of this includes customer details. Orders count for the affiliate, not for a
particular post. The Liteimport dashboard doesn't show visits; for orders and commission,
see [Affiliate analytics](./affiliate-analytics.md).

</Staging>

## Viewing commissions

The referral code list and the **Commissions** list below it show each amount in its
own currency, e.g. `THB 200`. For day-by-day totals, see
[Affiliate analytics](./affiliate-analytics.md).

The **Commissions** list shows 20 commissions per page, newest first. When there are
more, use **Previous** and **Next** below the list to see older ones.

<Staging source="liteimport#277">

The amounts on the **Affiliates** page count only commissions in the company's default
currency:

- **Total Commissions Paid**: the commissions paid to all affiliates.
- **Earnings** of each affiliate: all the commissions they have earned, whatever their
  status, including those not paid yet.

Commissions in another currency, such as those earned before the company changed its
default, are left out of both amounts. They still appear in their own currency in the
**Commissions** list on the affiliate's page. If you change the default currency, both
amounts switch to commissions in the new one.

</Staging>
