---
name: true-roas
description: Work out true ROAS after returns (RTO) and cash-on-delivery for an Indian D2C store, using Kiwihaul ad, order and shipping data. Use when the user asks about real ROAS, RTO impact, COD vs prepaid, or whether ads are actually profitable.
---

# True ROAS after RTO

Platform ROAS (Google, Meta) counts every order, including COD orders that are later returned to origin (RTO). Indian D2C RTO rates are often 20–40% on COD, so platform ROAS can be far too high.

1. Default range: last 30 days, ending 7 days ago (recent orders haven't been delivered or returned yet). Tell the user why.
2. `get_performance` with `group_by: "channel"`: spend and platform ROAS.
3. `get_orders_summary`: net revenue, COD share, RTO rate and value, blended ROAS, RTO-adjusted ROAS, split by payment method.
4. For a breakdown by day or extra detail, `list_fields` then `run_query` on the `roas_after_rto` view (money in paise).

## Output

| | Platform ROAS | Blended ROAS | RTO-adjusted ROAS |
|---|---|---|---|

Then: RTO rate on COD vs prepaid, revenue lost to RTO, and 2–3 levers (prepaid discount, COD confirmation calls, pin-code blocking, excluding high-RTO audiences). Note that blended ROAS divides all store revenue by all ad spend, so it includes organic sales.
