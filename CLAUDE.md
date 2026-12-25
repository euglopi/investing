# Repo Rules and Agreements

How this repo is organized and the rules for adding to it. Claude reads this file automatically when working in the repo.

Last updated: 2026-12-25

## Two separate strategies

- **Long-term investing:** [Stock Buy Checklist](stock-buy-checklist.md). Hold for years and sell when the reason for owning breaks. Position caps: under 5% starting out, never over 10%.
- **Short-term trading:** [Trading Playbook](trading-playbook.md) and [Trade Log](trade-log.md). Hold days to weeks, with risk-based sizing and stops.
- **Stock research:** one file per stock in `theses/` (for example `theses/nvda.md`), following the report standard below.
- Keep them apart. A long-term holding doesn't get a trading stop, and a losing trade doesn't become a long-term holding.

## Who does what

- Claude runs every checklist and playbook step, including step 0, and gives a verdict with evidence for and against. Eugene makes the final call.
- Every correction Eugene makes becomes a rule in this file, in the same change as the fix.
- Change only what Eugene asks for. Propose any other changes and wait for a yes.

## Shorthand

- **"p" = position summary.** One section per Robinhood account, each with: a positions table (shares, average cost, price, invested, value, gain $ and %) ending in a total row; cash and how much of it open orders hold; open orders, each with the stock's current price. Totals are computed in code. Exclude USDC everywhere (holdings, deposits and cash figures): it pays contractors and isn't an investment. Leave it out silently; don't mention it unless asked. Shown in chat only, never saved to the repo.
- A shorthand defined here overrides the usual meaning of that single letter.

## Following big investors

- Filings are a source of ideas, not buy signals. Every idea goes through the checklist or the playbook.
- Check every claim in a stock pitch (social posts, newsletters) against the filings and current data. Say what's wrong or missing.
- Purchase prices are rarely disclosed. A 13F shows only quarter-end value. 13Ds and Form 4s show exact trade prices. Label any price worked out from other data as an estimate and show how it was worked out.
- A saved collection of posts (for example an Instagram collection) is checked in 1 run and reported in 1 message, never in batches with stops between them: for each post the link, who posted it, and a Claim | Check table (true / false / misleading / opinion) with dated numbers and sources; then the stocks worth running through the checklist and a 1-line recommendation. Transcripts and captions stay outside the repo.
- Pershing Square is tracked with a weekly filings digest (Saturday mornings) and real-time EDGAR feed alerts. See [Tracking Investor Trades](tracking-investor-trades.md).

## Report standard

- Every stock report follows [theses/_template.md](theses/_template.md): status, verdict, key unknown, confidence; sections 0–7 in checklist order, each headed with its result; catalysts; short-term call; changes; sources. No checklist table: pass criteria live only in the [Stock Buy Checklist](stock-buy-checklist.md).
- Say everything once. No number, point or meaning appears twice in a report. Simple and concise wins: fewest words, tables over prose.
- Reports hold facts, results and important commentary (for example, analyst ratings, what the price implies). No calculation notes or method explanations; those rules live here.
- No lazy answers, ever. Answer every item with the latest measured number and its date; never write "recheck later," "unknown" or "not set" without first checking primary sources (filings, company releases, SEC records). If something truly isn't public, say what is known and when it's expected.
- Report what happened, not what was expected: confirm events (for example, a missed filing) against the record before stating them as fact.
- No jargon (for example "priced for a cliff," "binary event," "guide"). Use plain words; define a needed term once.
- When a company is one of a few makers of something, name the others.
- When comparing with a rival, say who it is in the same line (for example, "CXMT, China's state-backed memory maker").
- Customer or supply contracts: give their length, end year and share of sales covered. Keep one-year commitments separate from multi-year contracts.
- Every number carries a date. Personal positions (cost, gain/loss) go in chat only, never the repo.
- Recent events go in section 0's evidence. Changes: one short line per update.
- Watchlist and Pass reports replace sell triggers with "Revisit if" triggers in step 6.
- Answers in chat follow the same order. Whenever a report is updated, show the full updated report in chat.

### Debt (section 3), how it's figured (not written in reports)

- Debt table: cash ÷ debt, net debt ÷ EBITDA (the checklist test: under 3), debt ÷ EBITDA, interest coverage, credit rating (S&P / Moody's, with any watch or outlook change). Show the company, its two closest peers and the industry.
- Company and peer figures from StockAnalysis (debt includes leases), so all compare on one basis; industry figures from Damodaran. Write "Not published" where no industry figure exists.
- Show free cash flow (last 12 months) as a share of operating profit, so paper gains on investments don't hide a cash shortfall.

### Valuation (section 4), how it's figured (not written in reports)

- Today row: official closing price (not the last trade); trailing P/E from Robinhood (sources agree); forward P/E as a range across sources that disagree, named in Sources.
- Trailing P/E = price ÷ reported earnings (last 12 months). Forward P/E = price ÷ analysts' estimate; never call it "actual." Label valuation "P/E," not "x next year's earnings."
- Scenario P/Es: Bear = earnings 20% below consensus at the 5-year low P/E or today's forward P/E, whichever is lower; Base = consensus at the S&P 500's forward P/E; Bull = consensus at the 5-year median P/E.
- The scenario P/E column names the benchmark used (for example "5-year low") instead of repeating its number.
- Scenarios: no EPS column. Price = consensus earnings × P/E; a case that changes earnings says so in its label (for example "Bear: earnings 30% below consensus"). Prices built on forward ranges are ranges.
- Benchmarks: industry, closest rivals, S&P 500, own 5-year range, PEG. PEG uses expected EPS growth, never revenue growth.
- Add the leader premium/discount and analyst ratings.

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
