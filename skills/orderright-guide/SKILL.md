---
name: orderright-guide
description: This skill should be used when the user asks about OrderRight data or wants to change it — e.g. "what was yesterday's revenue", "show the Z report", "find order 1234", "list cashbook transactions", "how many out-of-house orders", "update the price of the burger", "create a new category", "add an extra group", "bulk change prices", "which happy hours are active". Guides Claude to pick the right OrderRight tool, scope by location and date, and always preview before writing.
---

# Working with OrderRight

OrderRight is a multi-tenant POS/CRM platform for restaurants. The OrderRight MCP server exposes read tools (reports, orders, cashbook, menu) and write tools (products, categories, extra groups). Follow these rules on every request.

## 1. Establish scope first

- Call `list_locations` when the user hasn't named a location, or the name is ambiguous. If the account has several locations, ask which one (or confirm "all locations") before pulling figures.
- Resolve relative dates ("yesterday", "last week", "this month") to explicit dates in the location's local time zone and state the range in the answer.
- Business days can run past midnight. When a figure looks off for a single day, mention that the Z report closes the business day, not the calendar day.

## 2. Pick the right read tool

See `references/tool-map.md` for the full mapping. Short version:

| Question | Tool |
|---|---|
| Revenue for a day/range | `get_daily_revenue` |
| Open-shift interim figures | `get_x_report` |
| Closed business day (fiscal) | `get_z_report` |
| Period summary of Z reports | `get_z2_report` |
| Delivery / takeaway figures | `get_out_of_house_report` |
| Find orders | `search_orders`, then `get_order_details` |
| Cash drawer / safe | `list_cashbook_sessions`, `list_cashbook_transactions` |
| Menu | `list_categories`, `list_products`, `get_product_details`, `list_extra_groups` |
| Promotions | `list_happy_hours` |
| Printer problems | `list_print_jobs` |

- Prefer reports over summing individual orders: reports reflect cancellations, refunds and voids correctly.
- For money, keep the currency and two decimals; label gross vs. net when the tool distinguishes them. Never round tax amounts.
- For anything larger than a handful of rows, summarise (totals, top items, outliers) and offer the detail rather than dumping it.

## 3. Writes: always preview, then confirm

Write tools change live menus at a restaurant. Never call a write tool directly.

1. Call the matching preview tool first:
   - `create_product` / `update_product` → `preview_product`
   - `create_category` / `update_category` → `preview_category`
   - `create_extra_group` / `update_extra_group` → `preview_extra_group`
   - `bulk_update_products` → `preview_bulk_update`
2. Show the user the preview in plain terms: what changes, old → new values, how many products are affected, and which location.
3. Ask for explicit confirmation. Only then call the write tool, with exactly the previewed values.
4. After the write, re-read the affected item (`get_product_details`, `list_categories`, …) and report the result.

Extra caution:
- Bulk updates: state the exact number of affected products and list a sample before confirming.
- Price and tax-rate changes affect fiscal records — call them out explicitly.
- Never delete or deactivate items the user didn't name.

## 4. Answer style

- Lead with the figure or result, then the scope (location, date range).
- If a tool errors or returns nothing, say so plainly and suggest the likely cause (wrong location, date outside business day, missing permission) instead of guessing numbers.
- Never invent figures. Every number must come from a tool result in this conversation.
