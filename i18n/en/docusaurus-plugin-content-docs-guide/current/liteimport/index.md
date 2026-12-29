---
id: index
title: Liteimport User Guide
description: "Liteimport cross-border purchasing user guide: buy through two channels, 1688 and Taobao, pre-alert parcels you bought yourself, and ship consolidated to Southeast Asia."
sidebar_position: 1
---

# Liteimport Cross-border Purchasing

**Being written.**

Liteimport is for customers buying in China and shipping to Southeast Asia: find products
from two channels, 1688 and Taobao, in the storefront and we buy them for you, or
pre-alert parcels you bought yourself, and we consolidate, bill and track them through
to the last mile.

## Shopping channels

The storefront offers two shopping channels: **1688** and **Taobao**. Products from both appear in the same search results and the same cart, and every product and order carries a **1688** or **Taobao** badge. After the order is placed, 1688 products are bought from the 1688 sellers and Taobao products are ordered on Taobao as a Taobao purchase; both are shipped to your company's China warehouse and consolidated from there. Search, ordering, purchasing and dashboard work for the Taobao channel are covered in [Taobao products](./taobao.md).

## International shipping options at checkout

For a signed-in customer, **International Shipping** on the checkout page lists the services the TMS offers for their customer type and delivery address (country and postal code), so customers may see different options. This works the same on the web, the Telegram mini-app and the Zalo mini-app.

- **Which address counts:** the delivery address the customer last picked in this browser or mini-app. If they haven't picked one there, or it has been deleted, their default address is used.
- **Customers with no delivery address yet:** the services are listed by customer type only, with Thailand as the destination.

**Only your company's own services:** several companies can share one TMS account, for example one selling to Thailand and one to Vietnam. So that customers don't see another company's services, each company can have its own list. You can see the list in the dashboard under **Settings → Integrations → Alpha Cargo → International Shipping Services**, but you can't edit it there. To add or remove a service, change the default or change the name customers see, contact us.

- **Companies with a list:** of the services the TMS offers, customers see only those on the list. The list's default comes first and is preselected. If the TMS doesn't offer the default to this customer, the next available service is preselected.
- **Companies without a list:** customers see every service the TMS offers.
- **The TMS offers this customer none of the listed services:** as long as the TMS account still has them, customers see them anyway, without filtering by customer type or delivery address. If none of the listed services exist in the TMS account any more, the list has no effect and customers see every service the TMS offers.

A listed service can have a separate name for the warehouse to sort by. For example, customers see a Vietnamese name while the dashboard list and the recipient on 1688 parcels use a Chinese one. Without a warehouse name, the dashboard list shows the name customers see, and the recipient on 1688 parcels has no service name.

If a customer can't see a service, first check that it is on the **International Shipping Services** list (if your company has one). Then check in the TMS their [account type](/guide/tms/partners/sender-accounts) and delivery address, and whether the service's selection conditions include that customer type and destination.

## The recipient in the China warehouse address

Parcels sent to the China warehouse are addressed to the warehouse's contact, followed by the customer's code. For example, with the contact "王小明" and the customer code `ABCDE`, the recipient is "王小明ABCDE". The code tells the warehouse whose parcel it is.

- **Parcels customers send themselves:** customers see this recipient under **China Warehouse Address** on the **Shipping-Only Service** page, and **Copy Address** includes it.
- **1688 orders:** the delivery address given to the 1688 seller uses the same recipient. If the chosen international shipping service has a name for the warehouse, that name comes first. If your company has no service list of its own, the service's name in the TMS is used.

The contact comes from the [unit](/guide/tms/settings/organization#units) in the TMS that stands for the China warehouse. If that unit has no contact, the recipient is the customer's code alone, and orders still go through.

## Price check when an order is placed

When a customer places an order from the checkout page, each product is checked again against its current price. This applies to both 1688 and Taobao products, on the web, the Telegram mini-app and the Zalo mini-app.

If a product's price has gone up noticeably, or the product or the chosen option can no longer be read, the order isn't created. The customer sees "Some prices or items in your cart have changed. Check your cart before ordering again." and goes back to the cart. The cart reloads those products and lists what changed in a **Cart items updated** window:

- **Prices have been updated:** shows the old and new price; the cart now uses the new one.
- **The following items are no longer available:** these products are removed from the cart once the customer confirms. A product without enough stock is listed here too, with the number left, and its quantity is reduced to that number.

The customer can then check out again.

**Shipping within China:** if 1688 charges more shipping when the order is placed than the checkout page showed, the order is charged the actual shipping, so the amount to pay is higher than on the checkout page. The payment page shows the actual amount to pay on the web, the Telegram mini-app and the Zalo mini-app, but doesn't say why it is higher than at checkout. If a customer asks, explain that the difference is the extra shipping 1688 charged. The shipping on the checkout page is what 1688 quotes for the way we place orders, so free delivery from a 1688 promotion (a daily deal, for example) that our orders don't get isn't shown as free at checkout either.

## Retrying after an order fails

When a checkout contains products from several 1688 sellers, a separate 1688 order is placed with each seller. If one of them fails, the customer sees "Failed to create order. Please try again." This works the same on the web, the Telegram mini-app and the Zalo mini-app:

- **Retrying from the checkout page:** if the products, quantities, shipping address and international shipping service are unchanged, the 1688 orders already placed are kept and only the remaining sellers are ordered from, so nothing is bought twice.
- **Changing something first, or leaving the checkout page and checking out again:** this counts as a new checkout, and new 1688 orders are placed. The 1688 orders left by the earlier attempt are cancelled as described below.
- **While the previous attempt is still being processed:** submitting again shows the same message. Wait a moment, then try again.

**Checkouts that are never finished:** the 1688 orders already placed are cancelled on 1688 automatically about 30 to 40 minutes after the customer's last attempt. A customer who retries after that long may see "Failed to create order. Please try again." once more; the next try places new orders.

**If 1688 refuses the cancellation** (for example, because the order is already paid), it isn't tried again, and the dashboard doesn't currently show a notice. You need to handle such an order on 1688 yourself, but not too early: while a checkout is unfinished, its 1688 orders are normally missing from the dashboard, the customer's retry may still use them, and each retry restarts the wait. Wait until at least 2 hours after the order was placed on 1688. If it still isn't cancelled there and you still can't find it in the dashboard, handle it then.

## How it relates to TMS

A pre-alerted parcel becomes a waybill in TMS — consolidation, billing and tracking
run through the same transport flow. The TMS side is covered in the
[TMS User Guide](/guide/tms/).

## Language of product information

When you browse in Thai, 1688 products found by keyword or image search, and the title,
attributes and options on a product's detail page, are shown translated into Thai.

<Staging source="liteimport#75">

Thai product information now comes straight from 1688. A product 1688 hasn't translated
into Thai yet is shown in the original Chinese; switch to English if you need to read it.
A product detail you viewed before may keep its earlier translation for a while.

</Staging>

Taobao provides product information in Chinese, English and Russian. In Thai or any other language, the English text is translated into the customer's language.

## Indonesian

The storefront, the dashboard, the delivery app and the sender mini-app can all be switched to Indonesian, listed as **Bahasa Indonesia** in the language options. A customer can set it on their profile page in the storefront, and a company can pick it under **Settings → Company → Company Information → Default Language** in the dashboard. A customer whose language is Indonesian also gets the chatbot's replies and order notifications in Indonesian, and product titles and details are translated into Indonesian. The storefront's guide articles have no Indonesian version yet and are shown in English.

## When a Zalo sign-in doesn't go through

When a customer signs in with Zalo in the Zalo mini-app and it doesn't go through, they come back to the login page, which says why:

- "Zalo is not responding. Please try again." Zalo didn't answer in time. Nothing is wrong with the customer's Zalo account; they can sign in again after a moment.
- "Sign-in did not go through. Please try again." The sign-in failed for another reason, for example because Zalo refused it. Ask the customer to sign in again.

The message is in the customer's language. Once they have signed in, they return to the page they were trying to open.

## Order notifications

**Language:** order notifications to a customer (tracking updates, a cancelled order and so on) use the first of these that applies:

1. the language the customer set themselves;
2. the language of the market the company's customer-service channel serves: a company on Zalo is in the Vietnam market, so its notifications are in Vietnamese;
3. the company's default language;
4. English.

A new customer (signing in with a social account such as Zalo, or registering by email) no longer gets the company's default language copied onto them; until they set a language themselves, the channel and the company default decide. Languages copied this way earlier have been cleared: those equal to the company's default, and on a Zalo company any language other than Vietnamese. A customer who had chosen the company's default language themselves (or a language other than Vietnamese on a Zalo company) needs to set it again.

**Cancelled by the supplier:** when a 1688 supplier closes an order, the order is still cancelled, but the customer gets a cancellation notice only if they had paid for it. A customer who hadn't paid gets no notice.

**Email for customers with no linked chat:** when a customer hasn't been linked to a chat with the shop, notifications go to the email address on their account. The sender is shown as your company name, and the language follows the order above. This covers orders that are paid, shipped, cancelled, refunded or changed in price, tracking updates, and the reminder to pay shipping once a parcel reaches the warehouse. Customers with a linked chat still get notifications there and don't get an email as well.

In these cases the customer gets no notification, and the dashboard doesn't tell you:

- **Email sending isn't turned on yet:** we have to turn it on; contact us to check.
- **The customer has no email address:** for example, they signed in with a social account that didn't provide one.

## The company's default currency

Under **Settings → Company → Company Information → Default Currency** in the dashboard, a company can pick **THB - Thai Baht (฿)**, **USD - US Dollar ($)**, **CNY - Chinese Yuan (¥)**, **VND - Vietnamese Dong (₫)**, **IDR - Indonesian Rupiah (Rp)** or **PHP - Philippine Peso (₱)**. The storefront shows prices in the company's default currency, and a customer can switch to any of these on their profile page.

- **Indonesian rupiah (IDR):** prices are whole numbers with dots between thousands, such as `Rp1.500.000`. As with dong, an amount due under Rp1,000 (say, the remainder after a coupon) isn't charged: the order counts as paid straight away.
- **Philippine peso (PHP):** prices have two decimals, such as `₱1,234.50`.

## Shipping fees in the web storefront

In the web storefront, customers see their shipping fees under **Shipments**, and pay by selecting packages under **At Warehouse** and tapping **Consolidate & Pay**. Both pages follow the company's settings.

**Currency:** shipping fees show in the company's default currency, or in Thai baht for a company with no default currency set. This only decides which currency the amounts are shown in; nothing is converted, so the default currency should match the currency TMS bills shipping in.

**Fee breakdown:** this depends on **Settings → Integrations → Alpha Cargo → Consolidation Model** in the dashboard:

- **Destination warehouse (e.g. Thailand):** **International Shipping** lists each package's fee and a subtotal, **Local Shipping** is the delivery fee of the consolidated master waybill, and the total is the sum of the two. A company that has never picked a model gets this one.
- **Origin warehouse (e.g. Vietnam):** packages aren't billed before consolidation, so **Packages** lists only their waybill numbers, with no amounts. **Shipping Fee** lists the master waybill's fee leg by leg, **International Shipping** first and then **Local Shipping**, and the total is the sum of the legs. For now, the web storefront's delivery address page can only look up areas by Thai postal code, so customers can't add an address in Vietnam or another country there, and may not be able to consolidate and pay on the web.

If the customer uses a coupon or points, the discount is then taken off the total.

### Paying shipping fees by card

After selecting packages under **At Warehouse** and tapping **Consolidate & Pay**, customers can choose **Card** and pay the shipping fee on Stripe's secure payment page. The Zalo and Telegram mini-apps don't take card payments for shipping fees.

**Turning it on:** connect your own Stripe account in TMS and tick **Card (Stripe)** in its payment methods; see [Stripe (card payments)](/guide/tms/settings/labels-integrations#stripe-card-payments) for the steps. There's nothing else to set up in the Liteimport dashboard: TMS decides which payment methods the page shows, and in what order.

**How a payment goes:**

1. The customer chooses **Card** and taps **Pay now**, and the page goes to Stripe's payment page.
2. After paying or canceling, the customer comes back to **At Warehouse** under **Shipments**, with the result at the top:
   - **Paid:** "Card payment received. Your shipment shows as paid once the payment is confirmed." The packages show **Paid** only after Stripe has notified TMS, which can take a moment. Remind customers not to pay again in the meantime.
   - **Canceled:** "Card payment was canceled. Nothing was charged."

**When the invoice can't be paid by card:** the page says "This payment method is not accepted for this invoice. Please choose another method." and stops listing that method, so the customer can pay the same invoice another way.

**If customers don't see Card or can't choose it,** check in TMS:

- **Card isn't listed:** **Card (Stripe)** isn't ticked in the payment methods, or the service on the invoice has **Restrict payment methods** turned on and **Card (Stripe)** isn't ticked in that service.
- **Card is grayed out as temporarily unavailable:** **Card (Stripe)** is ticked, but no Stripe account is connected yet.

**When only one payment method is offered,** what the page shows depends on the method:

- **Card:** the page lists **Card**, so customers know they'll pay by card before they tap **Pay now**.
- **A method that can't be used right now:** the page lists it grayed out, with the reason.
- **Any other available method** (a payment QR code, for example): the page shows no choice and uses that one.

## Settling in Vietnamese dong (VND)

A company's default currency can be Vietnamese dong: in the dashboard, go to **Settings → Company → Company Information → Default Currency** and pick **VND - Vietnamese Dong (₫)**.

- **PromptPay QR codes charge in Thai baht.** PromptPay settles only in baht, so a VND order is converted at the current rate when its QR code is created, rounded up to the whole baht so it is never undercharged. The pay page shows both the order amount and what the QR code charges ("The QR charges ฿X"), and so does a payment QR code sent in chat. The order and its payment stay recorded in VND.
- **Refunds go back in baht at the original rate.** A refund of an order paid by QR code pays back baht at the rate the payment was charged at, not at the rate on the day of the refund. Partial refunds work the same way.
- **Bank transfers aren't converted.** A VND order paid by bank transfer is paid in VND, so make sure the company has an active VND receiving bank account.
- **A storefront that sells to Vietnam can ask which bank the customer pays from** and give them a code that bank can use. See [Paying by bank (Vietnam)](./pay-by-bank.md).
- **Bank transfers in chat come with a VietQR code.** When a VND order is paid by bank transfer, the QR code sent in chat already has the receiving account, amount and transfer note filled in, and replaces the payment QR image uploaded for the account. The account's bank must be picked from the list; an account whose bank was typed in gets no VietQR code. The bank list in **Settings → Bank Accounts** includes Vietnamese banks such as ABBANK, HDBank, MSB, OCB, SHB and VIB.
- **The chat reply with a FlashPay QR code names the Vietnamese bank apps that can scan it:** VietinBank, BIDV, Sacombank and TPBank. Customers whose app can't scan it can reply there for help from staff.

### Reconciliation: amounts in bank statements

When you import a bank statement in **Reconciliation**, an amount that uses only one kind of separator (only dots, or only commas) is read like this: a separator that repeats (`1.500.000`, `1,500,000`), or appears once with exactly three digits after it (`500.000`, `1,500`), separates thousands; otherwise it is the decimal point (`1500.50`, `1500,5`). So `500.000` VND reads as 500,000, and `1,500` THB as 1,500. When an amount has both dots and commas (`1,234.56`, `1.234,56`), the last separator is still the decimal point.

Dong transfers have no decimals, but an order's exact amount can. So a VND payment and a bank statement line less than 1 ₫ apart count as the same amount. This applies to VND only.

## Recording a payment the customer has already made

When a customer has already paid outside the system, by their own bank transfer for example, staff can write the payment down in the dashboard. On the **Payments** page, click **Record payment**, choose the customer and the invoice, then fill in the payment. Or open an invoice under **Invoices** and click **Record payment** there.

- **Choosing the customer:** the dialog lists no customers when it opens. Type a customer code or name to see the matches, up to 20. When there are more, a note below the list says "Only the first matches are shown. Type more to narrow them down."
- **Choosing the invoice:** once you have chosen the customer, the dialog lists only the invoices that can still take a payment (**Open invoices**). Staff who may create invoices also see **Not yet invoiced**, with the charges that are on no invoice yet. Each list shows up to 20 entries per page; use **Prev** and **Next** to move through it, so older unpaid invoices can be found too.
- **Ticking charges on several pages:** charges you ticked under **Not yet invoiced** stay ticked when you change page. The number on the **Create invoice and continue** button is how many are ticked in total, including those on other pages.
- **When a list fails to load:** the dialog says "The list could not be loaded." That doesn't mean the customer has no unpaid invoices or charges.
- **Amount:** **Amount** is filled in with what the invoice still owes (**Outstanding**), even when part of it has already been paid. Until that figure has loaded, **Outstanding** shows "–" and **Amount** stays empty. If you enter more than **Outstanding**, the dialog warns you; check the amount before you save.

## A QR picture for a receiving account

<Staging source="liteimport#282">

Company admins can upload a payment QR picture for a receiving bank account, such as the bank's static QR code or a PromptPay QR code. Customers who pay a storefront order by bank transfer see it on the web storefront's payment page, or with the transfer details they get in chat (exceptions below). In the dashboard, go to **Settings → Bank Accounts** and click **Add account**, or edit an existing account. Under **Payment QR image**, click **Upload** and choose the picture. Check the preview below the field, then click **Save**.

- **Picture requirements:** PNG or JPG, up to 2 MB.
- **Saving waits for the upload:** the **Save** button is unavailable until the upload has finished.
- **You can paste a link instead:** put the picture's web address in the field. If the linked picture is larger than 2 MB, it isn't sent in chat, and the customer gets only the transfer details.
- **VND orders:** the web storefront's payment page shows this picture. When a VietQR code is sent in chat, this picture isn't used; an account whose bank was typed in has no VietQR code, so the chat still sends this picture. See [Settling in Vietnamese dong (VND)](#settling-in-vietnamese-dong-vnd).
- **Paying by bank (Vietnam):** when the storefront asks which bank the customer pays from, this picture isn't used in the Zalo mini-app or in chat, even for an account whose bank was typed in. See [Paying by bank (Vietnam)](./pay-by-bank.md).

</Staging>

## Taking an invoice payment by bank transfer

When you take an invoice payment by bank transfer in the dashboard, the modal shows where the customer sends the money. Open an invoice under **Invoices** and click **Take Payment**, or click **Create Invoice** under **Shipments**, and choose bank transfer: the **Where the customer sends the money** box lists the amount, bank, account name, account number and transfer reference (and the branch, if the account has one). The account number and the reference each have a **Copy** button, so you can pass them on to the customer. Ask the customer to put the transfer reference in the transfer note, so the payment is matched to this invoice. Then record the transfer and upload the payment slip as before.

The receiving account is picked from the bank accounts the company added under **Settings → Bank Accounts**.

- **No receiving bank account can take this transfer:** when no account can take it (there is none, or the accounts have reached their monthly cap), the bank transfer isn't started and the modal says "No receiving bank account can take this transfer. Add one or raise its monthly cap in Settings, or choose another payment method." Add an account or raise its monthly cap under **Settings → Bank Accounts** and try again, or use another payment method. **Record payment** shows the same message in the same case.
- **The bank transfer could not be started:** try again a little later.
- If the transfer started but no receiving account is shown, the modal says "No receiving account came back for this transfer". Check the bank accounts in Settings, and give the customer the account yourself.

## Order amounts in the dashboard

Open an order under **Orders** in the dashboard. Its **Order Summary** lists the amounts in two parts:

- **Customer pays:** what the customer has to pay, in your store's currency: **Goods** (markup included), **Delivery in China (seller → warehouse)**, any service fee and discount, and the total. For an order that pays shipping once, it also includes shipping to the customer's door; see [When staff record the payment](./pay-once.md#when-staff-record-the-payment).
- **Our cost on 1688** (**Our cost on Taobao** for a Taobao order): what buying from the seller costs: **Goods** (without the markup), **Delivery in China (seller → warehouse)** and the total, each in CNY and converted at the order's exchange rate. The exchange rate and the markup are shown below. This is where you edit the delivery in China.

When you collect money from a customer, go by **Customer pays**, not by the cost.

## Purchase numbers in the dashboard

### 1688 order numbers

An order bought from several 1688 sellers has several 1688 order numbers.

- **Order page:** open an order under **Orders** in the dashboard. **1688 Order ID** in **Shipping & Tracking** shows one link per 1688 order number, each opening that order on 1688.
- **Searching by 1688 order number:** type the start of a 1688 order number in the **Orders** list's search box to find every order with a number that starts that way.
- **All orders (platform admin):** the search box finds orders by our order number or by a 1688 order number (again matching its start).

In the storefront, the customer's order page also lists all of the order's 1688 order numbers, separated by commas.

**Each 1688 order number's status:** when an order has several 1688 order numbers, the order page shows, in brackets after each number, the status 1688 reports for that purchase, such as `waitsellersend` (waiting for the seller to ship), exactly as 1688 sends it. Each purchase's status updates on its own: when one seller ships, only that number's status changes and the others keep theirs. An order with a single 1688 order number shows no brackets: its status is under **1688 Status**. An order with several 1688 order numbers has no **1688 Status** field.

### Taobao purchase IDs

The search boxes of the **Orders** list and of All orders also find an order by the start of its **Taobao purchase ID**. Type the beginning of the ID: digits from the middle of an ID find nothing. When only a few digits are typed and many IDs start with them, the search finds at most the newest 100 orders by Taobao purchase ID; type more digits to narrow it down.

The order page's **Taobao purchase** card shows the Taobao purchase ID, its status and tracking; see [Handling Taobao purchases in the dashboard](./taobao.md#handling-taobao-purchases-in-the-dashboard).

## Syncing an order from 1688

In the dashboard, open an order under **Orders** that has a 1688 order ID, and click the refresh icon (**Sync from 1688**) next to **1688 Order ID** in **Shipping & Tracking** to fetch the order's latest status from 1688.

If 1688 refuses to return the order (for example, the purchasing account isn't allowed to view it), the reason 1688 gives is shown under the 1688 order ID, instead of only a generic failure message. It usually reads `1688 refused order <1688 order ID>: <error code> - <error message>`, with the code and message exactly as 1688 sends them (possibly in Chinese). Sort out the cause on the 1688 side (for example, check the purchasing account's authorization), then click refresh again.

## When a product page can't be opened

<Staging source="liteimport#139">

When a product page in the storefront can't be opened (for example, the product link is wrong, or the product comes from a channel your company doesn't have turned on), the customer sees a page in the storefront's language instead of a blank error page in English:

- **This product is not available**: there's no such product, or it can't be ordered through us. The page says the seller may have removed it or it can't be ordered through us, with a **Search for other products** button.
- **We could not load this product**: the product can't be read right now, either because it's no longer available or because of a temporary problem. The page offers **Retry** and **Search for other products**. If it still won't open after retrying, the product may no longer be available.

For now, a product the channel has taken down also shows **We could not load this product**; there's no separate "removed" message yet.

</Staging>

## What you can read today

- For API integration, see the [Developer Guide](/tms/).
- [Custom domains](./custom-domains.md): put your storefronts, delivery app and
  mini-apps on your own domains.
- [Affiliate analytics](./affiliate-analytics.md): the referrals, orders and
  commissions your affiliates bring in.
- [Referral codes and commissions](./referral-codes.md): add referral codes to an
  affiliate and set their commission.
- [Taobao products](./taobao.md): searching, ordering and purchase status on the Taobao
  channel, and handling Taobao purchases in the dashboard.
- [Return and refund](./returns.md): send a bought order back to the seller and refund the
  customer before its parcels leave the China warehouse.
- [Frequent shipper return coupons](./return-coupons.md): customers get a coupon when they pay a shipping
  invoice, and it comes off their next one.
- [Annual review](./annual-recap.md): one notice lets each customer see their own year of
  shipping.
- [Connect an AI agent](./ai-agents.md): customers let an AI agent search products, look up
  orders and prepare a checkout. Has to be turned on.
- [Paying shipping once, at checkout](./pay-once.md): smaller orders can be paid together with
  their international shipping. Has to be turned on.
- [Account pages](./account-pages.md): a page for each social media account, listing the
  products from its posts. Has to be turned on.
- For other Liteimport operating instructions, please get in touch — this guide is
  still being written.
