# OrderRight for Claude

Connect Claude to [OrderRight](https://orderright.de), the POS and ordering system for restaurants, cafés, bakeries and delivery services. Ask Claude about revenue, reports and orders in plain language, and let it maintain your menu — with a preview you confirm before anything is saved.

Made for restaurant owners and staff using OrderRight, as well as the OrderRight team.

## What you can do

- **Revenue and reports** — daily revenue, X report (open shift), Z report (daily closing), Z2 report (period summary), delivery and takeaway figures
- **Orders** — find orders by date, number, table, status or payment method and see full details
- **Cashbook** — cash drawer and safe sessions and individual cash movements
- **Menu** — view, create and change products, categories and extra groups; bulk price changes
- **Operations** — happy hours and printer jobs (e.g. "why wasn't the kitchen ticket printed?")

Example questions:

- "What was yesterday's revenue at the Main Street location?"
- "Show me last month's Z2 report."
- "Find all cancelled orders from Friday evening."
- "Raise the price of all burgers by €0.50." — Claude shows a preview and waits for your OK

## Components

| Component | Purpose |
|---|---|
| OrderRight MCP server (`https://prod.orderright.app/api/mcp`) | Connects Claude to your OrderRight account |
| `orderright-guide` skill | Teaches Claude which tool to use for which question, to scope answers by location and date, and to always preview changes before saving |

## Sign-in and permissions

- **Authentication:** OAuth. On first use you sign in with your existing OrderRight account. No API keys or tokens to manage.
- **Access:** Claude only sees what your OrderRight account can see — the same restaurants, locations and data as in OrderRight itself.
- **Read-only data:** revenue, reports, orders and cashbook can only be read, never changed.
- **Menu changes:** products, categories and extra groups can be created and changed. Every change is shown as a preview first and only saved after you confirm it.
- **No deletions:** the connector cannot delete anything.
- **Revoking access:** disconnect OrderRight in Claude's connector settings at any time.

## Tools

| Tool | Type | Description |
|---|---|---|
| `list_locations` | read | Locations your account can access |
| `get_daily_revenue` | read | Revenue per day for a location and date range |
| `get_x_report` | read | Interim report for the open business day |
| `get_z_report` | read | Daily closing report |
| `get_z2_report` | read | Aggregated closing reports for a period |
| `get_out_of_house_report` | read | Delivery and takeaway figures |
| `search_orders` | read | Find orders |
| `get_order_details` | read | Full details of one order |
| `list_cashbook_sessions` | read | Cash drawer / safe sessions |
| `list_cashbook_transactions` | read | Individual cash movements |
| `list_categories` | read | Menu categories |
| `list_products` | read | Products |
| `get_product_details` | read | Details of one product |
| `list_extra_groups` | read | Extra / modifier groups |
| `list_happy_hours` | read | Time-based price rules |
| `list_print_jobs` | read | Receipt and kitchen printer jobs |
| `preview_product` | preview | Preview a new or changed product |
| `preview_category` | preview | Preview a new or changed category |
| `preview_extra_group` | preview | Preview a new or changed extra group |
| `preview_bulk_update` | preview | Preview a change to several products |
| `create_product`, `update_product` | write | Save a confirmed product change |
| `create_category`, `update_category` | write | Save a confirmed category change |
| `create_extra_group`, `update_extra_group` | write | Save a confirmed extra group change |
| `bulk_update_products` | write | Save a confirmed bulk change |

## Requirements

- An OrderRight account ([sign up](https://myorderright.de/register))
- Claude (web, desktop or mobile) or Claude Code

## Support

- Contact: [orderright.de/kontakt](https://orderright.de/kontakt)
- Privacy policy: [orderright.de/datenschutz](https://orderright.de/datenschutz)
- Terms: [orderright.de/agb](https://orderright.de/agb)
- Legal notice: [orderright.de/impressum](https://orderright.de/impressum)

## License

Proprietary — © 2026 Order Right POS UG. See [LICENSE](LICENSE).
