# Repo Rules and Agreements

How this repo is organized and the rules for adding to it. Claude reads this file automatically when working in the repo.

Last updated: 2026-12-25

## Two separate strategies

- **Long-term investing:** [Stock Buy Checklist](stock-buy-checklist.md). Hold for years and sell when the reason for owning breaks. Position caps: under 5% starting out, never over 10%.
- **Short-term trading:** [Trading Playbook](trading-playbook.md) and [Trade Log](trade-log.md). Hold days to weeks, with risk-based sizing and stops.
- **Stock research:** one file per stock in `theses/` (for example `theses/nvda.md`), following the report standard below.
- Keep them apart. A long-term holding doesn't get a trading stop, and a losing trade doesn't become a long-term holding. A short-term buy gets its [Trade Log](trade-log.md) row the day it is bought, so a trade can't quietly turn into a holding.
- Every stock held has a report in `theses/`. A holding without one is flagged in every "p" summary until its report exists.
- **Portfolio shape:** Keep 10 to 15 regular target stocks. Show targets, buy now and watchlist separately. A target does not authorize a purchase. Understand each stock well enough to explain in 2 sentences and to defend against its bear case. When all slots are full, a new stock must displace a current holding. A stock without a current report in `theses/` is never added. Every ranked buy plan names the candidates retained after the [upside screen](stock-buy-checklist.md#analyst-and-price-checks), the order to buy them, the dollars for each over the stated period, and which existing holding each new name displaces if the list is full. For regular and Next Wave stocks, pick the company, maximum entry price and total position size first. A first lot of up to a quarter of the position may be bought at or below the report's **first-lot price**: the central case discounted at the required return, before any extra discount for uncertainty or a conservative multiple. The rest waits for the maximum entry price. Reports state both prices. Buying can use small daily amounts, milestone-based purchases or another justified schedule. No fixed count or timetable. Recheck the case, price and risk limits before each purchase. Keep **swap triggers** and **staged profit-taking** in the plan. A holding is swapped out only when its report's exit plan fires, a better-ranked stock's central case beats it by a stated margin after the swap's tax cost, or the AI-dependent or position cap is breached. A holding that passes its central-case price, or whose size passes 10% of capital, is trimmed in lots back toward its target weight, with the proceeds held as a cash reserve (target 10 to 20% of capital, rebuilt before any seasonally weak stretch such as September to October and the final weeks of the year) and redeployed in lots on a market drop of 10% or more. Trims follow those rules, never a forecast of when a dip will come; nobody can time one reliably, and the record shows the lots sold and the lots bought back. A 15% rise in 10 trading sessions without matching business news prompts a review, never a sale by itself; rising analyst targets never overrule a risk limit; hard caps and a broken thesis come first.
- **Next Wave:** Give Next Wave its own budget and track only breakout bets there. Next Wave, ETFs and earlier experiments do not count toward the regular stock limit. Track Next Wave’s cost, value, gain or loss and next milestone separately. Apply the [breakthrough test](stock-buy-checklist.md#early-next-wave-stocks) before admission. Never move a failed regular pick here to bypass a price test.
- Research biotech first, then quantum, robotics and other waves in the saved posts. For each wave, identify the posts, named companies, sales, profits and a fund for comparison. Keep funds outside the breakout budget. Apply the [shared portfolio limits](stock-buy-checklist.md#5-how-much-can-you-afford-to-be-wrong-about) across all groups.
- Every opportunity, portfolio or position review, including `p`, runs the [next-wave company review](theses/next-wave-sleeve.md#company-review).
- Positions bought before December 25, 2026 (NVDA, CRWV, HOOD, NFLX) are experimental: hold them, add nothing, sell nothing until Eugene says otherwise. Build the 10 to 15 stock list from scratch. Experimental holdings take no slots and supply no assumed sale proceeds. They count in every exposure figure (step 5 caps, the "p" AI-dependent line). If these holdings alone breach the AI limit, freeze new AI purchases. Only planned holdings can be trimmed without changing the experimental rule. Their step 6 checks still run after each filing; a triggered rule is recorded, and the decision waits for Eugene.

## Who does what

- Run every applicable checklist or playbook step, including step 0. Give evidence for and against. Label preliminary comparisons as screens. A screen alone never clears a buy. Eugene makes the final call.
- Save every correction Eugene makes and agreed refinements on GitHub in the same change. One owner per rule: research method lives in the checklist or playbook, working rules live here, and any other file links to the owner instead of restating it. Follow [Refining the checklist](stock-buy-checklist.md#refining-the-checklist).
- A change to the checklist, playbook or this file gets the other assistant's read (Claude reviews Codex, Codex reviews Claude) before it is saved. A Buy or Starter verdict gets the other assistant's challenge before Eugene acts on it. Watchlist, Hold and Pass reports need no review.
- Rule proposals, from either assistant, come as 1 table with the columns Rule | Change | Why | Cost, never as an essay. Discussion stays under the table.
- Change only what Eugene asks for. Propose any other changes and wait for a yes.

## Shorthand

- **"p" = position summary.** One section per Robinhood account, each with: a positions table (shares, average cost, price, invested, value, gain $ and %) ending in a total row; cash and how much of it open orders hold; open orders, each with the stock's current price. Totals are computed in code. Then 2 lines across accounts: "Holdings without a report: …" (or "none"), and "AI-dependent: X% of invested stocks, Y% of total investment capital", counting stocks held inside funds, against the 30% cap in [step 5](stock-buy-checklist.md#5-how-much-can-you-afford-to-be-wrong-about). Exclude USDC everywhere (holdings, deposits and cash figures): it pays contractors and isn't an investment. Leave it out silently; don't mention it unless asked. Shown in chat only, never saved to the repo.
- A shorthand defined here overrides the usual meaning of that single letter.

## Following big investors

- Filings are a source of ideas, not buy signals. Every idea goes through the checklist or the playbook.
- Check every claim in a stock pitch (social posts, newsletters) against the filings and current data. Say what's wrong or missing.
- A saved collection of posts (for example an Instagram collection or a Telegram notes chat) is reviewed in 1 run and 1 message, never in batches with stops between them, in 2 separate passes. **Coverage pass:** list every company named in any item (speech, captions, slides, screenshots, links), even private or without a ticker; match names to tickers and flag uncertain matches; separate pitches for or against a stock, reported trades, passing mentions, examples, ads and repeats; label outside ideas. **Opportunity pass:** every distinct company gets its own verdict (buy candidate, watchlist, pass or avoid) with a 1-line reason and current dated numbers, whether or not the claim about it was true, false, stale or a passing mention. A false claim lowers the source's credibility, never the company's; a company run by a founder with a proven record of turning a vision into a business (Elon Musk is the standard) gets the checklist's upside case before any verdict. Group the posts by theme (for example AI power and cooling, chip supply, big-investor buys), state the opportunity each theme claims, research it fresh with current numbers, and check only the claims a buy decision rests on; every other claim is marked not checked. The report lists each post's link and poster under its theme, the checked claims in a Claim | Check table (true / false / misleading / opinion) with dated numbers and sources, then every company in a verdict table; the strongest candidates get a 1-line recommendation each. Before sending, recheck the original items for companies the verdict table lacks and trace each verdict to its source; report missing material and unmatched ideas, and leave coverage open until every company is accounted for. Paid services, courses, copy-trading apps and private bond or fund offerings get a 1-line use / ignore / avoid verdict after a registration check (SEC adviser records, FINRA BrokerCheck, EDGAR), never a deep dive unless asked. Transcripts and captions stay outside the repo.
- Every time you review Instagram or Telegram, open the live collection or chat and include all new items since its last review. Compare post links or message IDs with the last private list, even if the count is unchanged. With no prior list, cover the full requested period. The same review also rechecks every earlier item against the current rules: any company named in an old post that has no verdict yet, or whose verdict predates a rule change, gets one in the same report, so a missed opportunity in old material is caught at the next review rather than never. Check again before finishing. Keep a private list with the cutoff, each item's companies and verdict dates, and gaps. Carry unread or failed items forward and report any gaps.
- Follow the [entry price evidence rules](tracking-investor-trades.md#comparing-entry-prices). Identify the filer, fund, security, transaction and reporting dates. Separate disclosed prices, ranges, estimated costs and missing data.
- Pershing Square is tracked with a weekly filings digest (Saturday mornings) and real-time EDGAR feed alerts. See [Tracking Investor Trades](tracking-investor-trades.md).

## Report standard

- Use this order for regular and Next Wave picks, including chat. Stock (company and ticker), Industry, 12-month avg. upside, Buy ratings, 12-month high target, Vs. trailing 12-month low / avg. / high, Allocation, Notes, Verified holders. Upside is the percentage change from the latest close to S&P Global’s mean 12-month analyst target. Buy ratings show Robinhood’s latest share of positive ratings. For the high target, show only the multiple or range of multiples. Divide each confirmed 12-month high target from Robinhood, S&P Global and other credible sources such as TipRanks by the latest close. Show matching values once. For the trailing comparison, show the latest close as a signed percentage above or below the regular-session low, average daily close and regular-session high, in that order. Adjust for splits, flag gaps and label shorter histories since listing. Date and link sources, flag missing data and keep modeled outcomes separate. After Allocation, use Notes for the edge, a distinctive insight and the main risk. Put Verified holders immediately to its right. Include only reviewed investors with dated evidence of ownership. Link public sources, distinguish personal and fund holdings, flag disclosed changes and check for later exits. Leave the cell blank without a verified holder. Show the regular stock count and every sector’s share of the regular stock budget, including zeroes. Keep cash separate. Name the main businesses and emerging products that materially affect the investment case. Follow the [analyst and price checks](stock-buy-checklist.md#analyst-and-price-checks) and the [sentiment and catalysts check](stock-buy-checklist.md#sentiment-and-catalysts) from the first screen. Show the close, the peak area in dollars with its dates, and how far the close is below it. Explain the [20-day average](stock-buy-checklist.md#analyst-and-price-checks) once.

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
- Selling is checked as rigorously as buying. After every earnings release or regulatory filing of a stock Eugene holds, re-read the report's step 6 and add 1 line to its Changes table: "Step 6 check: triggered" or "not triggered", with the date and the trigger. A triggered rule is decided on as written; a rule that proves wrong is rewritten for the next stock, never for the case in front of us.
- Recent events go in section 0's evidence. Changes: one short line per update.
- Watchlist and Pass reports replace sell triggers with "Revisit if" triggers in step 6.
- Answers in chat follow the same order. Whenever a report is updated, show the full updated report in chat.

### Debt (section 3), how it's figured (not written in reports)

- For ordinary operating companies, use the debt table. For banks, insurers and other exceptions, replace unsuitable measures with the industry tests in [step 3](stock-buy-checklist.md#3-financial-health) and explain why. Debt table: cash ÷ debt, net debt ÷ EBITDA (the checklist test: under 3), debt ÷ EBITDA, interest coverage, credit rating (S&P / Moody's, with any watch or outlook change). Show the company, its two closest peers and the industry.
- Company and peer figures from StockAnalysis (debt includes leases), so all compare on one basis; industry figures from Damodaran. Write "Not published" where no industry figure exists.
- Show free cash flow (last 12 months) as a share of operating profit, so paper gains on investments don't hide a cash shortfall.

### Valuation (section 4), how it's figured (not written in reports)

- Today row: official closing price (not the last trade); trailing P/E from Robinhood (check any disagreement); forward P/E as a range across comparable sources that disagree, named in Sources. Use matching periods and share classes. Use a suitable alternate measure where earnings multiples would mislead.
- Trailing P/E = price ÷ reported earnings (last 12 months). Forward P/E = price ÷ analysts' estimate; never call it "actual." Label valuation "P/E," not "x next year's earnings."
- Use [step 4](stock-buy-checklist.md#4-what-is-the-most-you-would-pay) for downside, central and upside assumptions. Use the same time horizon and matching accounting basis. Justify the valuation in each case and name the driver. Record a maximum purchase price independently of analyst targets.
- Apply the [analyst and price checks](stock-buy-checklist.md#analyst-and-price-checks) to every new or refreshed priority and comparison. Keep historical reports dated. Distinguish analyst targets from our estimates and market prices.

## Research standards

- Use current data, with dates, and link sources.
- Keep facts, estimates and opinions clearly separate.
- Use the checklist’s valuation comparisons. Explain whether a leader’s premium or discount is justified. State why each omitted comparison would mislead and give a suitable replacement.
- Not personal financial advice.

## Repo upkeep

- Whenever something is added, update the README index and the GitHub repo description ("About" box) in the same change. The README is the only watchlist; there is no spreadsheet copy.
- Each doc carries a "Last updated" date.
- The repo is public: no account numbers, emails, logins or other personal details.
- Write in plain language a 10th grader can follow.
- Commits: author `euglopi <246502058+euglopi@users.noreply.github.com>`, with a `Co-Authored-By` line naming the assistant that wrote the change (for example `Claude Fable 5.1 <noreply@anthropic.com>` or `Codex <noreply@openai.com>`), never a line crediting an assistant that didn't.
