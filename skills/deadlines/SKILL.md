---
name: deadlines
description: List opportunities closing soon or opening soon with Xlake, soonest first, with official links and honest dates. Use for "what closes this month", "what can I still apply to" and "what opens next" questions.
---

# Closing soon and opening soon with Xlake

Use the Xlake tools for time-based questions. Dates come only from the records; do not add dates from memory.

## Closing soon

1. Call `deadlines` with `days` set to the window asked for (default 14, at most 90). Add the same filters as `search` when the person gave them: `type`, `country`, `level`, `applicant_country`, `text`.
2. Present the list soonest first: title, organiser, deadline, official link (`apply_url`, else `url`), status and `last_checked`.
3. Flag anything closing within 7 days. For those, call `recheck` with the `id` and report whether the deadline still appears on the official page.

## Opening soon

1. Call `opening_soon` with `days` (default 60, at most 180) and the same filters.
2. Say clearly that these dates are **expected, from past cycles, not announced**. Never present an expected opening date as confirmed.
3. Give the official link so the person can watch the page.

## Month-by-month plans

For "what should I apply to over the next three months", combine `deadlines` (what closes) and `opening_soon` (what is expected to open) and group by month. Keep confirmed deadlines and expected dates visibly separate.

## Always

- `unverified` means the official page did not confirm the status recently: tell the person to check it.
- If a result says `degraded` or `incomplete`, say the list may be partial and narrow the query.
- Never state a deadline the record does not have.
