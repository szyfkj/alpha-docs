---
id: annual-recap
title: Annual review
sidebar_position: 7
staging: liteimport#165
---

# Annual review

The annual review is a page for customers that sums up their shipments over a whole year. The company publishes a notice with a link; a customer opens the notice in the shipping mini app, sees their own figures for the year, and gets a share image they can save or forward. The page shows the company's own name and logo.

The 2026 annual review is available now.

## What the customer sees

The page has three screens, one after the other as the customer scrolls down:

1. **Cover**: the title **Annual review**, a greeting, and thanks for choosing the company this year.
2. **Your shipments this year**:
   - **Shipments**: the number of waybills this year. For a customer who used consolidation, each consolidated master waybill counts once.
   - **Parcels received**: the number of parcels received at the warehouse this year. Shown only for customers who used consolidation.
   - **Total weight**: the waybills' weight added up, in kg.
   - **Freight paid**: the freight of paid waybills added up, in the company's default currency.
   - **Most used service**: the service used most often, and the number of shipments that used it.
   - **First shipment**: the date of the first shipment of the year.
   - **Busiest month**: the month with the most shipments; on a tie, the earlier month.
3. **Share your annual review**: the page draws an image; pressing and holding it saves it to the phone or sends it to a friend. The image contains only the company name and logo, the customer's name and the figures above.

Figures are counted by the date each waybill was created, and canceled waybills are not included. Months follow the time zone set for the company. A figure with nothing to show (for example, no paid waybills) is left out rather than shown as 0. For very large volumes, the page says the figures cover part of the year only. The figures are refreshed every few hours, not in real time.

A customer with no shipments that year (including one without a shipping account yet) sees a short thank-you instead of a page of zeros.

## Publishing the annual review

In the dashboard, open **Content → Notices** and click **New notice**:

- **Title** and **Body**: the notice's title and text, for example "Your 2026 annual review".
- **Link URL (optional)**: the annual review's address, which is the company's storefront domain followed by `/recap/2026`, for example `https://shop.example.com/recap/2026`. A language may come first, as in `https://shop.example.com/en/recap/2026`.

Once the notice is saved and active, customers who tap it in the notice bar on the mini app's home page see their own annual review. Each customer gets their own figures: the system makes a personal link for each customer when they open the notice, so one notice serves all customers.

Note:

- The link's domain must already be one of the mini app's business domains, or the mini app can't open the page.
- The personal link is valid for 24 hours after it is made. Opened later, it shows **This link is no longer valid**; the customer can go back to the mini app and open the review from the notice again.
- Until then, anyone who has the link can open it and sees that customer's own figures. So to share with friends, use the share image on the page, not the link.
- Typing the address straight into a browser (not through the notice) also shows **This link is no longer valid**.
- Notices with any other link are unaffected and open their address as before.
