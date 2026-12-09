---
name: morning-report
description: A short daily brief of yesterday's marketing and store performance from Kiwihaul, compared with the day before and the same day last week. Use when the user asks for a morning report, daily update or "how did yesterday go".
---

# Morning report

Build a brief for **yesterday** (IST).

1. `list_sources`: note any source that failed or hasn't synced in over a day.
2. `get_performance` with `group_by: "channel"` for yesterday.
3. `compare_periods` on `spend_inr` and on `roas`, period_a = same weekday last week, period_b = yesterday, `group_by: "channel"`.
4. If a store is connected, `get_orders_summary` for yesterday: orders, revenue, COD share, RTO-adjusted ROAS.
5. If IndiaMART is connected, `get_leads_summary` for yesterday.
6. `find_waste` for the last 3 days.

## Output

- One line headline: spend, revenue, RTO-adjusted ROAS.
- Up to 5 bullets: the biggest moves and why they matter.
- "Watch today": at most 3 concrete actions (pause, cap budget, check creative).
- Data notes: stale or missing sources.

Keep it under 200 words. INR in Indian format.
