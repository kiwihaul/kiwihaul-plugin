---
name: wasted-spend
description: Find Google Ads and Meta Ads campaigns that are spending without results, using Kiwihaul. Use when the user asks where money is wasted, what to pause, or which campaigns don't convert.
---

# Wasted spend

1. Default range: last 14 days (IST) unless the user gives one.
2. `find_waste` with `min_spend_inr` 1000 (lower it to 500 for small accounts with under ₹50,000 total spend).
3. `get_performance` with `group_by: "campaign"` for the same range to find a second tier: campaigns with conversions but ROAS under 1.
4. If a store is connected, `get_orders_summary`: when RTO rate is high, platform ROAS overstates results; flag campaigns that only look profitable before RTO.

## Output

A table: campaign, channel, spend (₹), conversions, ROAS, recommendation (pause / reduce budget / fix tracking / give more time).

Then total spend at risk per month if nothing changes. Say a campaign may still be in learning if it started in the last 7 days. These are suggestions: Kiwihaul is read-only and cannot change campaigns.
