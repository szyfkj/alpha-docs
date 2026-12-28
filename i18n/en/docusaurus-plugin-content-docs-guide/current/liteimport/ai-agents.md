---
id: ai-agents
title: Connect an AI agent
description: "How Liteimport storefront customers connect an AI agent to their account, what the agent can do, and how to disconnect it."
sidebar_position: 8
staging: liteimport#191
---

# Connect an AI agent

Customers can let an outside AI agent (an AI chat assistant, for example) connect to their storefront account. The customer confirms the connection on the storefront website, never gives the agent a password, and can disconnect it at any time.

:::note[Current limits]

A connected agent can currently search products, look up orders and track shipments; see [What an agent can look up](#what-an-agent-can-look-up). It can also get prices and manage a cart; see [Prices and the cart](#prices-and-the-cart). It can prepare an order for the customer to check and pay; see [Checking out from the AI agent cart](#checking-out-from-the-ai-agent-cart). And it can contact customer service for the customer; see [Contacting support](#contacting-support). An agent can't place an order or pay by itself.

:::

## Turning it on

The feature is turned on per company and is off by default. Contact us to turn it on or off. While it is off, the storefront doesn't show these pages and agents can't connect. Turning it off also stops agents that are already connected from reaching customers' accounts.

## Connecting an agent

The connection starts from the agent:

1. The customer chooses to connect the storefront in the agent, and the browser opens the storefront's **Connect an AI agent** page. A customer who isn't signed in signs in first.
2. The page shows the agent's name, the web address it returns to, and the permissions it asks for. The agent supplies its own name, so customers should check the return address and not allow one they don't recognize.
3. **Allow** makes the connection; **Deny** refuses it. Either way the customer goes back to the agent.

An agent can ask for these permissions, and the page lists only the ones it asked for this time:

- Search products and see prices
- Add, change and remove items in your cart
- Prepare an order for you to review and pay
- See your orders and their status
- Track your shipments
- Send messages to customer service for you

Before allowing an agent, customers should know:

- **The agent cannot pay**: the customer still makes every payment personally.
- **The cart is shared**: all the agents the customer connects share one cart, so each sees the items the others add. The customer can see and change it under **Me → AI agent cart**.
- **It works for this storefront only**: the connection is good for the storefront where the customer allowed it, not for another company's.

## What an agent can look up

<Staging source="liteimport#193">

Agents reach the storefront through MCP, a common protocol for connecting AI agents to outside services. If the agent asks for a server address, enter `https://<storefront domain>/api/agent/mcp`, replacing `<storefront domain>` with the domain customers use to open the storefront. We haven't yet tested a connection from a specific AI product such as ChatGPT or Claude, so try it yourself before recommending one to customers.

An agent can only find the customer's own orders and shipments. Asking for someone else's order or waybill number gets the same answer as a number that doesn't exist.

### Searching products

The customer can describe a product in words or send a 1688 product link. Only 1688 products can be searched for now; a Taobao link gets a "not found" answer. A search in words returns up to 5 products; a link returns that one product. Each comes with its title, photo, starting price, minimum order quantity and a link to it on the storefront.

### Looking up orders

The customer can ask about one order by its number, or see recent orders (10 by default, 20 at most). The agent sees the order status, payment status and total, and each item's variant and quantity. The Chinese courier numbers the sellers shipped with are given only when the customer asks by order number.

<Staging source="liteimport#267">

**Orders that paid shipping once:** when a checkout [paid international shipping with the goods](#smaller-orders-pay-shipping-with-the-goods), its orders have no totals of their own. The agent gets one amount for the whole checkout, covering all its orders and the shipping, and the shipping as a separate figure. For a cancelled order, the amount is the one from when the order was placed, not money still due. If these amounts can't be read at that moment, the agent gets no amounts for any of the orders, and the customer can see them on the order page.

</Staging>

### Tracking shipments

- **Without a number:** lists boxes awaiting payment, then boxes in transit, then packages that haven't been consolidated yet, up to 20 of each. Delivered shipments aren't included.
- **With an order number:** lists the packages of that order and the boxes they were consolidated into.
- **With a waybill number or Chinese courier number:** shows that package or box and its tracking events. The delivery courier's number for a consolidated box can't be looked up; the customer can ask the agent to list all shipments and find the box there.

Customers should know:

- **Recipient details:** the agent sees only the recipient's name and city, not the phone number or street address.
- **Estimated arrival:** the agent can't give one.
- **Shipping fees due:** when a consolidated shipment has unpaid fees, the agent tells the customer the amount but gives no payment link. Customers can pay shipping on the storefront website while they consolidate, but the website has no page for paying fees still due afterwards. The agent tells the customer to pay in the shop's mini app, if there is one, or to ask the shop how to pay, so your customer service may hear from them.

### Limits on the number of lookups

Counts start again at the top of each hour. Each agent connection has its own limit, and all of a company's connections together have another:

| Lookup | Per connection, per hour | Per company, per hour |
|---|---|---|
| Searching products | 30 | 600 |
| Looking up orders | 60 | 3,000 |
| Tracking shipments | 60 | 3,000 |

Over a limit, the agent is told how long to wait before trying again.

</Staging>

<Staging source="liteimport#194">

## Agents that support Poppy

Poppy (Personal Agent Protocol 1.0) is an open protocol that lets personal AI agents discover and use a business's services. Once connecting AI agents is turned on for your company, the storefront supports it automatically, with nothing else to set up. We haven't yet tested it with a real Poppy agent, so try it yourself before recommending one to customers.

**Finding the storefront:** the agent can read the storefront's name, logo, the MCP server address described above and the permissions it can ask for from `https://<storefront domain>/.well-known/poppy.json`, so customers don't have to enter a server address. The file is public and contains no customer information. For a company that doesn't have the feature turned on, the address returns a 404.

**Searching before connecting:** an agent that supports Poppy can search the storefront's products before the customer connects an account, with the same results as in [Searching products](#searching-products). Getting prices, using the cart, getting a checkout link, looking up orders, tracking shipments and contacting support still require the customer to sign in and allow the connection. Agents that don't support Poppy must be connected before they can search.

Searches before connecting are counted separately and don't use up connected customers' lookups. These counts also start again at the top of each hour:

| Lookup | Per user of an agent, per hour | Per company, per hour |
|---|---|---|
| Searching products (before connecting) | 10 | 200 |

</Staging>

<Staging source="liteimport#198">

## Prices and the cart

Once a customer has connected an agent and allowed the permissions, they can ask it for prices and have it put products in the AI agent cart. Agents can currently look up and add 1688 products only.

### Asking for a price

The customer can have the agent list a product's variants with their list prices and stock, then pick one variant and compare the price of up to 3 order quantities at a time. Each price is based on what 1688 quotes for that exact quantity, bulk prices included, and is split into:

- the goods
- China shipping
- the service fee
- the amount due at checkout, which is the sum of the three

International shipping is not included; it is paid separately after the goods are weighed. If the customer gives a country or a saved address and the seller gives the product's weight, the agent can also give a separate estimate of international shipping, for comparison only. A product without a weight can still be priced, just without the shipping estimate.

If a quantity is below the seller's minimum order or more than the stock, the agent is told why, and the other quantities are still priced. Prices can change until checkout.

### The AI agent cart

Each customer has one AI agent cart on the storefront, shared by all the agents they connect. It is separate from the cart the customer normally uses on the storefront, and items don't move between the two.

On the storefront website, **Me → AI agent cart** shows each item's variant, unit price, line total, who added it and when its price was checked. The customer can change quantities or remove items here, and agents then see the cart as the customer left it.

- **Up to 50 lines:** each variant of a product takes a line of its own.
- **Out of stock** or **No longer sold:** the line isn't counted in the goods total.
- **Below the seller's minimum order:** this is only a reminder, and the item can stay in the cart. Quantities of all variants of the same product count together.
- **No more than the stock:** if the quantity is higher, the page shows **The seller does not have that many in stock.** and the quantity stays as it was.
- **Estimated goods total:** covers the goods only, at the last checked list prices, without China shipping, the service fee or international shipping. The price an agent gets for a specific quantity can differ. Opening the cart checks again any price last checked more than an hour ago, for up to 10 products at a time.

If an agent changed the cart at the same moment, the page says so and shows the current cart, and the customer makes the change again. The same goes for agents, so nobody's change is overwritten.

To order what is in this cart, see [Checking out from the AI agent cart](#checking-out-from-the-ai-agent-cart).

### Limits on prices and cart changes

These are counted in the same way as the [limits on the number of lookups](#limits-on-the-number-of-lookups):

| Action | Per connection, per hour | Per company, per hour |
|---|---|---|
| Viewing product details and prices | 20 | 400 |
| Viewing or changing the cart | 60 | 1,200 |

Customers viewing or changing the cart themselves on the storefront don't count towards these limits.

</Staging>

<Staging source="liteimport#200">

## Checking out from the AI agent cart

An agent can't place an order or spend the customer's money. It can only make a checkout link; the order is placed when the customer opens the link, signs in, checks the order and confirms it. We haven't yet tested this with real 1688 orders and payments, so go through it once yourself before recommending it to customers.

### Getting to the checkout page

- **From the agent:** the customer asks for a checkout link, for everything in the cart or only some of the items. The agent needs the **Prepare an order for you to review and pay** permission. It gets the amount due now, the items left out and the link.
- **On the storefront website:** the customer clicks **Check out** under **Me → AI agent cart**, which covers everything in the cart that can be bought.

A link works for 24 hours, and only for the customer it was made for. Each customer has one open checkout at a time: a new one replaces the earlier one, whose link then offers **Open the newest checkout** instead.

<Staging source="liteimport#267">

### Smaller orders pay shipping with the goods

If your company has [paying shipping once](./pay-once.md) turned on, a smaller order from the AI agent cart pays international shipping together with the goods, as on the storefront's own checkout page. The customer can't choose to pay it later. [Whether a customer can pay once](./pay-once.md#whether-a-customer-can-pay-once) explains which orders count as smaller.

- **What the agent gets:** how the shipping is paid, and an amount due now that already includes it. If the price isn't ready within the waiting time, the agent gets an amount without shipping.
- **What the page shows:** a **Shipping to your door** line, **Total, all included**, and the recipient's name and city. While it shows **Calculating the shipping price...**, the customer can't confirm yet.
- **Which address is used:** the saved address the agent chose, or else the customer's default one. It can't be changed on this page.
- **If the shipping price changes before the customer confirms:** a lower price is charged as it is. If it is higher, even slightly, or shipping can no longer be paid with the order, nothing is ordered. The page shows the new total, and the customer confirms again.

Other orders still pay shipping after weighing: those that get the bulk rate, have goods that need special shipping, or have no shipping price. So does a customer with no saved delivery address: unlike on the storefront's own checkout page, they can still order here, and the page offers **Add** to add an address.

The price an agent gives for a single product still doesn't include international shipping. How shipping is paid is decided at checkout, for the whole order.

</Staging>

### Checking and confirming

The **Check your order** page shows the China warehouse address, the items by seller, and the amount due now, which is made up of the goods, shipping to the China warehouse and the service fee. The customer chooses an international shipping service, then clicks **Confirm and pay**. The order is placed at that point, and the storefront's usual payment page opens. Items from several sellers become one order per seller, paid for together in one payment.

- **International shipping isn't included:** the customer pays it separately, after the goods reach the warehouse and are weighed.
- **Prices follow the quantity:** they are what 1688 quotes for the exact quantities, so they can differ from the prices in the cart. The page then also shows the cart price.
- **Not in this order:** lists items that are out of stock, below the seller's minimum order or can't be bought right now. If 1688 refuses a seller's order, all of that seller's items are left out. They stay in the cart.
- **Changing the order:** changes to the cart don't change a checkout that has already been made. The customer changes the cart, then checks out again.
- **Coupons** can't be used on this page.

</Staging>

<Staging source="liteimport#215">

**International shipping services on this page:** they are listed for the customer's type and default delivery address. They can differ from the storefront's own checkout page, which uses the address the customer last picked. If the chosen service is no longer offered to this customer when they confirm, nothing is ordered.

</Staging>

<Staging source="liteimport#201">

### If prices or stock change

Prices are held for the 24 hours the link works, and are checked with 1688 again when the customer confirms. Unless the total is up by more than 2%, the customer never pays more than the amount shown on the page:

- **Prices are down:** each item, and each seller's shipping to the China warehouse, is charged at the lower of the price shown and the latest price. The customer may pay less than the page showed; the payment page has the actual amount.
- **The total is up by 2% or less:** the order is placed, and the customer isn't charged for the increase.
- **The total is up by more than 2%:** nothing is ordered yet. The page shows the old and new totals, and the order is placed only if the customer clicks **Approve the new total and pay**.
- **An item can no longer be bought:** nothing is ordered. The customer changes the cart and checks out again.

Other times when a customer can't check out right away:

- **The international shipping service can't be used:** if the chosen service is no longer offered, or the services can't be read at the moment, nothing is ordered. The page says so, and the customer chooses a service again or tries later.
- **The order is being confirmed in another tab or on another device:** the **Confirm and pay** button can't be clicked for the moment. The page updates by itself every few seconds, with no need to reload: it shows **Go to payment** once the order is placed, or turns the button back on if it wasn't.
- **The cart changes just as the customer clicks Check out:** no checkout is made. The cart page says so and shows the current cart, and the customer checks it and clicks **Check out** again.

</Staging>

<Staging source="liteimport#200">

### After confirming

The ordered quantities leave the AI agent cart, and everything else stays. Confirming again doesn't place a second order. A customer who hasn't paid yet can open the link again and click **Go to payment**. Once confirmed, the link keeps working for this after the 24 hours, unless the orders have been cancelled.

### Limits on checkout links

These are counted in the same way as the [limits on the number of lookups](#limits-on-the-number-of-lookups):

| Action | Per connection, per hour | Per company, per hour |
|---|---|---|
| Making a checkout link | 5 | 100 |

Customers clicking **Check out** themselves don't count towards these limits.

</Staging>

<Staging source="liteimport#197">

## Contacting support

Once a customer has connected an agent and allowed it to send messages to customer service for them, they can ask it to pass a problem on to the shop, for example "two lamps in order 1985 arrived broken, tell the shop". The agent opens a support case and gives the customer a case number (S followed by 6 letters or digits) and a link to the case's page.

- **Order number:** optional. If given, it must be one of the customer's own orders; otherwise no case is opened.
- **Problem:** up to 2,000 characters.
- **Photos:** up to 5 `https` links to photos. The links are not opened or checked.

A case only tells the shop about the problem; it doesn't cancel or refund anything by itself. Sending exactly the same request again within an hour doesn't open a second case: the customer gets the same case number with a new link, and the earlier link stops working.

### Setting up the inbox for cases

Cases go to your Chatwoot. Until you set an inbox for them, agents can't open cases.

1. In Chatwoot, create an inbox of the API type for cases from AI agents, and add the staff who will handle them.
2. In the dashboard, under **Settings → Integrations → Chatwoot**, enter that inbox's ID in **AI agent inbox ID** and save.

If you want a chatbot to answer first, assign the bot to this inbox in Chatwoot. We haven't tested this with a real Chatwoot account yet, so open a case yourself before you rely on it.

### Handling cases

Each case is a new conversation in that inbox. It starts with the customer's problem, followed by a private note that only staff can see, with the case number, the agent's name, the customer's contact details, the order's status and payment status, a link to the order in the dashboard, and the photo links. Photo links come from the agent and haven't been checked, so take care when opening them.

Staff reply in the conversation, and the customer sees the reply on the case's page. The page shows text only: a photo or file sent on its own doesn't appear. Private notes are never shown to the customer.

:::note[Customers aren't told about replies]

Customers get no notification when staff reply; they see the reply only when they open the case's page again. If the problem is urgent, contact the customer another way as well.

:::

### What customers see

The agent's link opens the **Support case** page. The link works for 30 days.

| Who opens the link | What they see |
|---|---|
| The customer the case was opened for, signed in | The case number, problem, order, photo links and messages with the shop, with a box to write more. The page refreshes every 15 seconds while it is open. |
| Someone who isn't signed in, or is signed in to another account | Only the case number and when the case was opened, not the problem, order or messages. |
| Staff signed in as that customer from the dashboard | The same, and they can't write messages. Staff handle the case in Chatwoot. |

If your company has set a chat channel under **Settings → Chat Channel**, the page also shows that channel (LINE, WhatsApp, Zalo, Telegram or WeChat) to anyone who opens the link, so the customer can chat instead, and reminds them to quote the case number.

After the link expires, the page shows only the case number, when the case was opened and the chat channel. The customer can no longer see the details or write there, and needs to contact the shop directly and quote the case number.

### Limits on contacting support

These are counted in the same way as the [limits on the number of lookups](#limits-on-the-number-of-lookups):

| Action | Per connection, per hour | Per company, per hour |
|---|---|---|
| Contacting support | 5 | 200 |

Messages customers write themselves on the case's page don't count towards this limit.

</Staging>

## Viewing and disconnecting agents

On the storefront website, **Me → Connected AI agents** lists each agent with its name, the date it was connected and the date it was last used.

After the customer clicks **Disconnect** and confirms, the agent loses access to the account at once. To use it again, the customer connects again from the agent.

If an agent doesn't use the connection for 30 days, its access expires and the customer needs to connect again.

<Staging source="liteimport#196">

## Seeing agents' calls in the dashboard

**Growth → AI agents** in the dashboard shows what connected agents did in your shop, for which customer, and how it went. Staff see the page if connecting AI agents is turned on for your company and they have permission to view customers.

The page shows the **Last 7 days** by default; you can switch to the last 24 hours, 30 days or 90 days. Calls are kept for 90 days.

- **Summary:** choose **By agent** or **By customer**. Each row shows the number of calls, how many were **OK**, **Errors** or **Rate limited**, the average duration, the tools used and the time of the last call. The busiest come first.
- **Latest calls:** lists each call with its time, agent, customer, tool, outcome, duration and arguments. Click a row in the summary to see only that agent's or customer's calls, and click it again to clear the selection. You can also filter by outcome.

Tools appear under their technical names: `find_products` searches products, `get_orders` looks up orders and `get_shipments` tracks shipments.

**Rate limited** means the call was over one of the [limits on the number of lookups](#limits-on-the-number-of-lookups). In **Latest calls**, a call that ended in an error also shows a code for the reason, which doesn't always mean something is broken:

| Code | Meaning |
|---|---|
| `not_found` | The order, shipment or product link wasn't found, for example because the number is mistyped or isn't this customer's. Taobao links also get this code. |
| `invalid_arguments` | What the agent sent isn't valid, for example an order number that isn't made of digits, or a product variant that doesn't exist or that the seller has removed. |
| `unavailable` | The storefront couldn't answer at that moment, for example because product search, product information or shipment tracking was temporarily unavailable. |

**What customers say isn't stored:** the **Arguments** column holds only the names of the arguments (`query`, for example), not the words, links or numbers the customer asked about, and not the answers the agent got.

Requests refused before any lookup, because the agent isn't connected, its connection has ended or the customer didn't allow that permission, don't appear here.

</Staging>

<Staging source="liteimport#199">

### Searches before connecting

The page also records product searches that an agent supporting Poppy makes before the customer connects an account (see [Agents that support Poppy](#agents-that-support-poppy)). The storefront doesn't know who the customer is at that point, so these calls look different:

- **By agent:** the agent is shown by its web address instead of its name, with a **Signed out** badge. Calls the same agent makes after a customer connects are listed separately, under its name.
- **By customer:** all searches before connecting are combined in one **Signed out** row; you can't tell which customer they were for.
- **Latest calls:** the agent column shows the web address and the customer column shows **Signed out**.

A search over one of the limits for searching before connecting shows as **Rate limited**. At most 300 calls made before connecting are recorded per company per hour. Calls beyond that don't appear here; whether a call is recorded doesn't change the answer the agent gets. Records of connected customers' calls aren't affected.

</Staging>

<Staging source="liteimport#198">

### Calls for prices and the cart

The page also records when an agent asks for a price or views or changes the cart: `get_product` gets product details and prices, and `update_cart` views or changes the cart. Changes customers make themselves on the storefront aren't recorded.

A call over one of the [limits on prices and cart changes](#limits-on-prices-and-cart-changes) shows as **Rate limited**. Besides the codes above, these calls can show:

| Code | Meaning |
|---|---|
| `out_of_stock` | The quantity for the cart is more than the seller has in stock. |
| `cart_changed` | The customer or another agent changed the cart before this agent's change. The agent gets the current cart and can make its change again. |
| `cart_full` | The cart would go over 50 lines; some items have to be removed first. |

When an agent changes several items at once and one of them isn't accepted, none of the changes are made. A price request where one quantity is below the minimum order or more than the stock doesn't count as an error.

</Staging>

<Staging source="liteimport#200">

### Calls for checkout links

The page also records when an agent makes a checkout link, under the tool name `checkout`. An **OK** call means only that a link was made, not that the customer ordered or paid. What customers do themselves on the cart and checkout pages isn't recorded. A call over one of the [limits on checkout links](#limits-on-checkout-links) shows as **Rate limited**. The codes for errors:

| Code | Meaning |
|---|---|
| `cart_changed` | The cart changed after the agent last read it. The agent gets the current cart and can try again. |
| `checkout_in_progress` | The customer was confirming the earlier checkout at that moment, so it couldn't be replaced. |
| `out_of_stock`, `below_minimum` | None of the items could be ordered, for example because the seller doesn't have enough in stock or the quantity is below the seller's minimum order. |
| `invalid_arguments` | What the agent sent isn't valid, for example the cart is empty, an item it named isn't in the cart, it didn't say which variant or cart version it meant, or there are more than 50 variants from one seller. |
| `unavailable` | None of the items can be bought right now, or the prices couldn't be checked. |

If only some of the items can't be bought, the link is still made without them, and the call counts as **OK**.

</Staging>

<Staging source="liteimport#197">

### Calls to contact support

The page also records when an agent contacts support, under the tool name `contact_support`. It doesn't show the case number or the problem; see the case itself in Chatwoot. A call over one of the [limits on contacting support](#limits-on-contacting-support) shows as **Rate limited**. The codes for errors:

| Code | Meaning |
|---|---|
| `not_found` | The order wasn't found or isn't this customer's. |
| `invalid_arguments` | The problem is missing or too long, the order number isn't valid, there are more than 5 photo links, or a photo link isn't `https`. |
| `unavailable` | **AI agent inbox ID** isn't set, or Chatwoot couldn't be reached at that moment. |

</Staging>

## When an agent can't connect

| Message on the page | Cause and what to do |
|---|---|
| **This connection request has expired or was already answered. Ask the agent to start again.** | A connection request is valid for 10 minutes and can be answered once. Start again from the agent. |
| **This connection request was not found for this shop.** | The link is incomplete, or the request came from another storefront. Start again from the agent. |
| **This account belongs to another shop. Sign in with your account for this shop.** | The customer is signed in with another storefront's account. Sign in with the account for this one. |
| **You are signed in as this customer from the dashboard. Only the customer can allow an AI agent, from their own login.** | Staff can't allow an agent on a customer's behalf. The customer needs to sign in and do it. |
