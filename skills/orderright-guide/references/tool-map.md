# OrderRight tool map

## Locations
- `list_locations` — all locations the signed-in user can access. Use first to resolve the location for every other call.

## Reports and revenue
- `get_daily_revenue` — revenue per day for a location/date range. Default for "how much did we make".
- `get_x_report` — interim report of the currently open business day/shift; does not close anything.
- `get_z_report` — the fiscal closing report of a business day. Use for "Z report", "Tagesabschluss", end-of-day figures.
- `get_z2_report` — aggregated Z reports over a period (week/month). Use for period totals and accountant requests.
- `get_out_of_house_report` — delivery and takeaway figures.

## Orders
- `search_orders` — find orders by date, number, status, table, payment method etc.
- `get_order_details` — full detail for one order: items, extras, payments, cancellations.

## Cashbook
- `list_cashbook_sessions` — cash drawer / safe sessions (open, close, counted amounts).
- `list_cashbook_transactions` — individual cash movements (deposits, withdrawals, tips, differences).

## Menu (read)
- `list_categories`, `list_products`, `get_product_details`
- `list_extra_groups` — modifier/option groups attached to products.
- `list_happy_hours` — time-based price rules.

## Menu (write — preview first)
| Write | Preview |
|---|---|
| `create_product`, `update_product` | `preview_product` |
| `create_category`, `update_category` | `preview_category` |
| `create_extra_group`, `update_extra_group` | `preview_extra_group` |
| `bulk_update_products` | `preview_bulk_update` |

## Operations
- `list_print_jobs` — receipt/kitchen printer jobs and their status. Use for "bon wasn't printed", "kitchen printer issues".
