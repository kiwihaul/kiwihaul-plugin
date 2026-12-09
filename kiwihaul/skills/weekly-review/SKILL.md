---
name: weekly-review
description: A weekly performance review across ads, store, payments and leads from Kiwihaul, comparing last week with the week before. Use when the user asks for a weekly review, weekly report or week-over-week summary.
---

# Weekly review

Last week = previous Monday to Sunday (IST). Prior week = the 7 days before it.

1. `list_sources`: flag stale or failing sources.
2. `compare_periods` with `group_by: "channel"` on `spend_inr`, `conversion_value_inr` and `roas`.
3. `compare_periods` with `group_by: "campaign"` on `roas`: top 3 gainers and top 3 losers (ignore campaigns under ₹2,000 spend).
4. `get_orders_summary` for both weeks: orders, revenue, COD share, RTO rate, RTO-adjusted ROAS.
5. `get_leads_summary` for both weeks, if leads exist.
6. `find_waste` for last week.

## Output

1. Summary (3 lines): spend, revenue, RTO-adjusted ROAS, each with week-over-week change.
2. Channels table with changes.
3. Campaign winners and losers.
4. Store health: COD, RTO, payments.
5. Leads, if any.
6. Next week: 3–5 specific actions, each tied to a number above.

INR in Indian format. Say clearly when a change is too small to matter.
