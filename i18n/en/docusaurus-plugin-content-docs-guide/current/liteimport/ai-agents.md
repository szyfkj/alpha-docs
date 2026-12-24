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

A connected agent can currently search products, look up orders and track shipments; see [What an agent can look up](#what-an-agent-can-look-up). Managing the cart, preparing orders and messaging customer service are not available yet: an agent can't do these even if the customer allowed them.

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
- **The cart is shared**: every agent the customer connects uses the same cart as the customer, so each sees the items the others add.
- **It works for this storefront only**: the connection is good for the storefront where the customer allowed it, not for another company's.

## What an agent can look up

<Staging source="liteimport#193">

Agents reach the storefront through MCP, a common protocol for connecting AI agents to outside services. If the agent asks for a server address, enter `https://<storefront domain>/api/agent/mcp`, replacing `<storefront domain>` with the domain customers use to open the storefront. We haven't yet tested a connection from a specific AI product such as ChatGPT or Claude, so try it yourself before recommending one to customers.

An agent can only find the customer's own orders and shipments. Asking for someone else's order or waybill number gets the same answer as a number that doesn't exist.

### Searching products

The customer can describe a product in words or send a 1688 or Taobao product link. A search in words returns up to 5 products; a link returns that one product. Each comes with its title, photo, starting price, minimum order quantity and a link to it on the storefront.

### Looking up orders

The customer can ask about one order by its number, or see recent orders (10 by default, 20 at most). The agent sees the order status, payment status and total, and each item's variant and quantity. The Chinese courier numbers the sellers shipped with are given only when the customer asks by order number.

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

**Searching before connecting:** an agent that supports Poppy can search the storefront's products before the customer connects an account, with the same results as in [Searching products](#searching-products). Looking up orders and tracking shipments still require the customer to sign in and allow the connection. Agents that don't support Poppy must be connected before they can search.

Searches before connecting are counted separately and don't use up connected customers' lookups. These counts also start again at the top of each hour:

| Lookup | Per user of an agent, per hour | Per company, per hour |
|---|---|---|
| Searching products (before connecting) | 10 | 200 |

</Staging>

## Viewing and disconnecting agents

On the storefront website, **Me → Connected AI agents** lists each agent with its name, the date it was connected and the date it was last used.

After the customer clicks **Disconnect** and confirms, the agent loses access to the account at once. To use it again, the customer connects again from the agent.

If an agent doesn't use the connection for 30 days, its access expires and the customer needs to connect again.

<Staging source="liteimport#196">

## Seeing agents' calls in the dashboard

**Growth → AI agents** in the dashboard shows what connected agents looked up in your shop, for which customer, and how it went. Staff see the page if connecting AI agents is turned on for your company and they have permission to view customers.

The page shows the **Last 7 days** by default; you can switch to the last 24 hours, 30 days or 90 days. Calls are kept for 90 days.

- **Summary:** choose **By agent** or **By customer**. Each row shows the number of calls, how many were **OK**, **Errors** or **Rate limited**, the average duration, the tools used and the time of the last call. The busiest come first.
- **Latest calls:** lists each call with its time, agent, customer, tool, outcome, duration and arguments. Click a row in the summary to see only that agent's or customer's calls, and click it again to clear the selection. You can also filter by outcome.

Tools appear under their technical names: `find_products` searches products, `get_orders` looks up orders and `get_shipments` tracks shipments.

**Rate limited** means the call was over one of the [limits on the number of lookups](#limits-on-the-number-of-lookups). In **Latest calls**, a call that ended in an error also shows a code for the reason, which doesn't always mean something is broken:

| Code | Meaning |
|---|---|
| `not_found` | The order, shipment or product link wasn't found, for example because the number is mistyped or isn't this customer's. A Taobao link can also get this code when the day's Taobao lookups are used up. |
| `invalid_arguments` | What the agent sent isn't valid, for example an order number that isn't made of digits. |
| `unavailable` | The storefront couldn't answer at that moment, for example because product search or shipment tracking was temporarily unavailable. |

**What customers say isn't stored:** the **Arguments** column holds only the names of the arguments (`query`, for example), not the words, links or numbers the customer asked about, and not the answers the agent got.

Requests refused before any lookup, because the agent isn't connected, its connection has ended or the customer didn't allow that permission, don't appear here. Neither do product searches made before a customer connects an account.

</Staging>

## When an agent can't connect

| Message on the page | Cause and what to do |
|---|---|
| **This connection request has expired or was already answered. Ask the agent to start again.** | A connection request is valid for 10 minutes and can be answered once. Start again from the agent. |
| **This connection request was not found for this shop.** | The link is incomplete, or the request came from another storefront. Start again from the agent. |
| **This account belongs to another shop. Sign in with your account for this shop.** | The customer is signed in with another storefront's account. Sign in with the account for this one. |
| **You are signed in as this customer from the dashboard. Only the customer can allow an AI agent, from their own login.** | Staff can't allow an agent on a customer's behalf. The customer needs to sign in and do it. |
