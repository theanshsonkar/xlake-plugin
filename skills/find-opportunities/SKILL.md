---
name: find-opportunities
description: Find scholarships, fellowships, research programmes, grants, internships, hackathons, startup programmes or student jobs with Xlake, and present each with its official link, deadline, status and the date Xlake last checked it. Use when someone asks what they can apply to, or asks about a specific programme.
---

# Find opportunities with Xlake

Xlake is a read-only lookup of student and early-career opportunities. Each record links to the organiser's own page and carries the quote that proves its deadline. Use the Xlake tools; do not fill gaps from memory or other websites.

## Steps

1. **Know the person.** If you do not already know them, ask for their country (of citizenship or residence), study level (undergraduate, graduate, PhD, or early career) and field, and what kind of opportunity they want. Wait for the answer.
2. **Search.** Call `search` with keywords in `text`, and narrow with `type` (for example `scholarship`, `fellowship`, `research`, `grant`, `internship`, `hackathon`, `job`), `country`, `level` and `applicant_country` (two-letter codes such as `IN` or `US`). Keep `limit` small (10 is the default; 20 is the most).
3. **Open the promising ones.** For each result worth showing, call `get` with its `id` to read eligibility, the deadline and the quote that proves it.
4. **Check near deadlines.** If a deadline is within about a week, call `recheck` with the `id` before telling the person to rely on it.

## How to present each result

- Title and organiser.
- **Official link**: `apply_url` if present, otherwise `url`. Never link to a reposting or aggregator site instead.
- **Deadline**, with the quote from the official page when the record has one. If the record has no deadline, say "deadline not stated". Never estimate or invent one.
- **Status**: `open`, `upcoming`, `closed` or `unverified`. For `unverified`, say plainly that Xlake could not confirm it on the official page recently and the person should check that page.
- **Last checked**: the record's `last_checked` date.
- Eligibility: mark something as a fit only when the official text supports it; otherwise say "check eligibility on the official page".

## Limits to respect

- If a result says `degraded` or `incomplete`, tell the person the list may be partial and narrow the query (`text`, `country`, dates).
- Xlake does not apply on anyone's behalf, write applications, or store anything about the person. Point them to the official page to apply.
- An empty result means Xlake holds no match for that query. Say so; do not fill the list with guesses.
