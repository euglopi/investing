# Repo Rules and Agreements

How this repo is organized and the rules for adding to it. Claude reads this file automatically when working in the repo.

Last updated: 2026-12-05

## Two separate strategies

- **Long-term investing:** [Stock Buy Checklist](stock-buy-checklist.md). Hold for years and sell when the reason for owning breaks. Position caps: under 5% starting out, never over 10%.
- **Short-term trading:** [Trading Playbook](trading-playbook.md) and [Trade Log](trade-log.md). Hold days to weeks, with risk-based sizing and stops.
- **Stock research:** one file per stock in `theses/` (for example `theses/nvda.md`), following the report standard below.
- Keep them apart. A long-term holding doesn't get a trading stop, and a losing trade doesn't become a long-term holding.

## Who does what

- Claude runs every checklist and playbook step, including step 0, and gives a verdict with evidence for and against. Eugene makes the final call.
- Every correction Eugene makes becomes a rule in this file, in the same change as the fix.
- Change only what Eugene asks for. Propose any other changes and wait for a yes.

## Following big investors

- Filings are a source of ideas, not buy signals. Every idea goes through the checklist or the playbook.
- Check every claim in a stock pitch (social posts, newsletters) against the filings and current data. Say what's wrong or missing.
- Purchase prices are rarely disclosed. A 13F shows only quarter-end value. 13Ds and Form 4s show exact trade prices. Label any price worked out from other data as an estimate and show how it was worked out.
- Pershing Square is tracked with a weekly filings digest (Saturday mornings) and real-time EDGAR feed alerts. See [Tracking Investor Trades](tracking-investor-trades.md).

## Report standard

- Every stock report uses [theses/_template.md](theses/_template.md): status, market cap, verdict, key unknown, confidence, checklist table with pass criteria, then sections in checklist order (0 → 7), sell triggers, catalysts, short-term call, change log, sources.
- Section 4 holds all P/E in one place: Today row, price scenarios, benchmarks (industry, rivals, S&P 500, own 5-year range) and PEG.
- Say everything once. No number, point or meaning appears twice in a report; the checklist's Why column summarizes in words without numbers. Recent events go in section 0's evidence.
- Scenarios have no EPS column. Price = consensus earnings × P/E; a case that changes earnings says so in its label (for example "Bear: earnings 30% below consensus").
- Every number carries a date. Personal positions (cost, gain/loss) go in chat only, never the repo.
- Answers in chat follow the same order.
- Whenever a report is updated, show the full updated report in chat, not just the changes.
- Fewest words per point. Distinct points only; no repeats. Tables over prose.
- No jargon (for example "priced for a cliff," "binary event," "guide"). Say it in plain words; define a needed term once.
- Label valuation as "P/E" (trailing, forward), not "x next year's earnings."
- The Today row shows today's price and both P/Es: trailing (real reported earnings) and forward (analysts' estimate). Never call a forward P/E "actual."
- Price: the official closing price, not the last trade.
- Trailing P/E: Robinhood (sources agree on it).
- Forward P/E and other estimates: show the range across sources that disagree, and name them. Scenario prices built on them are ranges too.
- PEG uses expected EPS growth, never revenue growth.

## Research standards

- Use current data, with dates, and link sources.
- Keep facts, estimates and opinions clearly separate.
- Compare valuation on the same basis (forward vs. forward, past vs. past) against the industry, the closest rivals, the stock's own 5-year range, the market and its growth (PEG). Note whether the company is the market leader and whether its premium or discount makes sense. Use the P/E table in the checklist.
- Not personal financial advice.

## Repo upkeep

- Whenever something is added, update the README index and the GitHub repo description ("About" box) in the same change.
- Each doc carries a "Last updated" date.
- The repo is public: no account numbers, emails, logins or other personal details.
- Write in plain language a 10th grader can follow.
