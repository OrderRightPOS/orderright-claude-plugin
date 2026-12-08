# OrderRight plugin

Connects Claude to OrderRight and teaches it how to use it well. Made for restaurant owners and staff using OrderRight, as well as the OrderRight team.

## What's inside

- **OrderRight connection** — the OrderRight MCP server at `https://prod.orderright.app/api/mcp`. Each person signs in with their own OrderRight account the first time, so everyone only sees the restaurants and locations they already have access to.
- **OrderRight guide (skill)** — picks the right tool for questions about revenue, X/Z reports, orders, cashbook, menu and printers; scopes answers by location and date; and always shows a preview and asks before changing products, categories or extra groups.

## Try it

- "What was yesterday's revenue at <location>?"
- "Show me last month's Z2 report."
- "Find all cancelled orders from Friday evening."
- "Raise the price of all burgers by 0.50 €" (Claude previews first and waits for your OK)

## Requirements

- An OrderRight account. No API keys or environment variables needed — sign-in happens via OAuth on first use.
