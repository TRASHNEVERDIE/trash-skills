---
name: web-scraping-public-data
description: Collect public web data politely, respecting robots.txt, terms, and rate limits.
---

# Web Scraping Public Data

Scraping suits public information like listings or schedules for personal analysis. Be a
good guest: identify yourself, go slow, cache, and stop if the site says no.

## When to use

- Gathering public listings for comparison or research
- Monitoring a public page you are allowed to access
- Building a dataset from open, public sources
- Checking your own site's pages in bulk

## Workflow

1. **Check permission first.**
   Read robots.txt and the site's terms; if scraping is disallowed, use an official API
   or stop.
2. **Prefer official APIs.**
   APIs are stable, documented, and clearly permitted; scrape only when none exists.
3. **Identify your client.**
   Set an honest User-Agent with contact info; never impersonate a browser to evade
   blocks.
4. **Fetch slowly.**
   One request at a time with delays, respect 429 and Retry-After, back off
   exponentially.
5. **Cache aggressively.**
   Save pages locally during development; never refetch unchanged data in a loop.
6. **Parse robustly.**
   Use a real HTML parser, select by stable structure, handle missing fields
   gracefully.
7. **Store raw plus parsed.**
   Keep raw HTML snapshots so parser fixes do not require refetching.
8. **Respect privacy.**
   Collect only public, non-personal data; do not harvest emails or phone numbers.
9. **Validate output.**
   Row counts, duplicate checks, spot-check against the live page manually.

## Quality checks

- [ ] Request rate stays low and stops on 403/429 signals
- [ ] Dataset contains no personal data
- [ ] Parser survives a missing field without crashing the run
- [ ] Source and collection date recorded with the data

## Pitfalls

- Ignoring robots.txt or terms because everyone does it
- Rotating proxies or accounts to bypass rate limits or bans
- Scraping behind a login you do not own or have rights to
- Hammering a small site with parallel requests
