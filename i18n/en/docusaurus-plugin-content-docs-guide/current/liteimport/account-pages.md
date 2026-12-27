---
id: account-pages
title: Account pages
description: "Give each social media account its own shop page listing the products in its posts: what customers see, and how staff manage pages, products and prices in the Liteimport dashboard."
sidebar_position: 10
staging: liteimport#211
---

# Account pages

Each social media account can have its own page on your storefront. Put the link in the
account's profile, and followers see the products from its posts, with prices and a way to
order. Your marketing system sends the accounts and products; staff manage the pages in the
dashboard under **Growth → Account pages**.

## Before you start

You need:

- **The feature switched on and your marketing system connected.** We set up both, so please
  contact us.
- **A verified storefront domain.** Set **Customer storefront** under **Settings → Domains**;
  see [Custom domains](./custom-domains.md). Without a domain, the pages have no working link.
- **A chat channel.** Fill it in under **Settings → Chat Channel**. Without one, the pages show
  no chat button.

Staff need the **Landing Page** permission in their role: **View** to see account pages, and
**Write** to change them.

<Staging source="liteimport#253">

This permission is now called **Account pages** in the role settings. Existing roles keep the
access they have, so there is nothing to set up again.

</Staging>

## What customers see

A page's address is your storefront domain followed by `/welcome/<account>`, for example
`https://shop.example.com/welcome/mai-shop-tiktok`. It is available in all 12 storefront
languages.

**Product list**: the most recently posted products come first, each with its picture, name,
our price and code. If there is a local shop price, it is shown too, and when our price is
lower the page says by what percentage. Customers can search by product name or code, or
filter by category. If they can't find a product, **Ask us to find it** opens a chat.

**Product page**: opening a product shows the two prices side by side, the date they were
checked, and these buttons:

- **Order this**: opens the product in your storefront, where the customer chooses options
  and pays.
- **Ask on LINE** (or the name of your chat channel): copies a message with the product's code
  and name, then opens your shop's chat for the customer to paste and send it. Some channels,
  such as WhatsApp, fill the message in automatically. Shops that only have a WeChat QR code
  show the code here instead.
- **See the post**: opens the post that mentioned the product.

The page also has **How to order**, which explains the four steps from picking a product to
receiving it.

:::note[The price may differ when ordering]
Prices on an account page come from your marketing system or from staff edits. After the
customer clicks **Order this**, the storefront's product page works out the price again at that
moment, with shipping charged separately, so the two prices can differ.
:::

<Staging source="liteimport#253">

**`/welcome` without an account**: your storefront domain followed by `/welcome`, with no account
after it, is your shop's chat page. It is only for contacting the shop: it shows the chat button, or
the QR code for WeChat shops that have set one (both, if a chat link is set too). If no chat channel is set, it goes to the storefront home page.

This address no longer shows a coupon, video or price comparisons, and **Landing Page**, the
dashboard menu entry for editing them, has been removed. If an ad points to `/welcome`, use an
account's page address instead.

</Staging>

## Managing accounts

**Account pages** lists every account your marketing system has sent, with its manager, number
of products, and visits and chats over the last 7 days. The top of the page shows when
marketing last sent the accounts.

- **Find an account**: search by account or manager name, or filter by platform.
- **Switch a page on or off**: use the switch in the account's row. When a page is off,
  customers who open the link see a page-not-found message.
- **Switch on a page for each new account**: on by default. If you turn it off, staff have to
  switch on each new account's page. Existing accounts aren't affected.

**Needs attention** lists:

- **Accounts with a product that has no price.** A product without our price isn't shown on
  the page until you add one.
- **Accounts turned off in marketing whose page is still on.** Turning an account off in
  marketing doesn't switch off its page. Switch it off yourself if you no longer need it.

Visits are counted per browser tab: opening the same account's page several times in one tab
counts once. Chats are the number of times customers tapped a chat button on the account's
page, whether or not they went on to send a message.

## Managing one account

Click an account's name to open it:

- **Link for the account's profile**: click **Copy** and paste it into the social media
  account's profile. The address stays the same even if the account is renamed later.
- **Introduction on the page**: shown under the account's name, up to 120 characters. Leave it
  empty for the standard line.
- **Products on the page**: search by name or code, and edit a product's name, our price and
  category. Name and price changes are saved when you leave the field.

**When products appear**: once a post is recorded as published in your marketing system, its
products are added to the page of the account that posted it. A product can get its code before
the post goes out, so that the video can mention it, but it isn't on the page until then.

**Changes that affect every account**: a product has the same code, name, price and category on
every account's page, so a change in one place shows on all of them. Only the
**Shown / Hidden** switch applies to the current account alone.

**When marketing sends the same product again**:

- A name changed by staff is kept.
- A price changed by staff is kept until marketing sends a price with a later check date.
