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

Agents can be connected and disconnected now, but the tools that let them search products, manage the cart, look up orders and so on are not available yet. Until they are, a connected agent can't do the things listed below.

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

- **The agent cannot pay**: the customer still makes every payment on the storefront website.
- **The cart is shared**: every agent the customer connects uses the same cart as the customer, so each sees the items the others add.
- **It works for this storefront only**: the connection is good for the storefront where the customer allowed it, not for another company's.

## Viewing and disconnecting agents

On the storefront website, **Me → Connected AI agents** lists each agent with its name, the date it was connected and the date it was last used.

After the customer clicks **Disconnect** and confirms, the agent loses access to the account at once. To use it again, the customer connects again from the agent.

If an agent doesn't use the connection for 30 days, its access expires and the customer needs to connect again.

## When an agent can't connect

| Message on the page | Cause and what to do |
|---|---|
| **This connection request has expired or was already answered. Ask the agent to start again.** | A connection request is valid for 10 minutes and can be answered once. Start again from the agent. |
| **This connection request was not found for this shop.** | The link is incomplete, or the request came from another storefront. Start again from the agent. |
| **This account belongs to another shop. Sign in with your account for this shop.** | The customer is signed in with another storefront's account. Sign in with the account for this one. |
| **You are signed in as this customer from the dashboard. Only the customer can allow an AI agent, from their own login.** | Staff can't allow an agent on a customer's behalf. The customer needs to sign in and do it. |
