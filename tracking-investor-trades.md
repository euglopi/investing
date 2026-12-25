# Tracking Investor Trades

How to see what big investors buy and sell, how fast each source is, and what it shows.

Last updated: 2026-12-25

## The short version

There is no legal way to see a hedge fund's trades the moment they happen. The fastest sources are below. Use them as a source of ideas, then run each idea through the [Stock Buy Checklist](stock-buy-checklist.md) for long-term holds or the [Trading Playbook](trading-playbook.md) for short-term trades.

## Sources, fastest first

| Source | Who it covers | How fast | Shows prices? |
|---|---|---|---|
| ARK trade emails | Cathie Wood's ARK funds | Same evening | Shares only |
| Form 4 | Company executives, directors, and anyone owning over 10% of a company | Usually within 2 business days | Transaction price, weighted average or non-purchase terms. Read footnotes. |
| 13D | Investors crossing 5% of a covered class who must file 13D. Others may use 13G. | Within 5 business days of crossing 5%; material changes within 2 business days | Check Item 5(c) and exhibits for recent transactions, prices or ranges. Not a full cost history. |
| Investor's own posts and letters | Whoever chooses to share | Whenever they want | Sometimes |
| Congress trading reports | Members of Congress | Up to 45 days | Dollar ranges only |
| TipRanks | Repackages the sources in this table | As fast as each underlying filing (see below) | Same as the filing |
| 13F | Managers exercising discretion over at least $100M in covered securities | Up to 45 days after each quarter ends | No. Quarter-end shares and market value |

## Comparing entry prices

Trace each investor’s position from entry through the latest public evidence. Show the date and size of each known addition, cut, exit or re-entry. Check buy and sell prices under the rules below, with trade and disclosure dates. State the last confirmed position, any gaps and what changed for the investment case. A missing entry alone does not prove a sale. A full exit ends that stake’s support until a confirmed repurchase.

1. Confirm manager, fund, share class and instrument. Check the latest filing and amendments. Keep the trade date, reporting date and public release date separate.
2. Check the transaction code and notes. Distinguish an open-market purchase from a grant, option exercise, conversion, private placement or shares with special rights. A Form 4 code P can cover an open-market **or private** purchase.
3. Label a disclosed execution price, weighted average, range or stated fund cost precisely. A block price does not establish the cost of all shares. If estimating an average, show the arithmetic, date, rounding and assumptions. Without enough evidence, say the price is undisclosed. Never use a 13F value divided by shares as a buy or sell price.
4. After adjusting for splits and currency, report (current price ÷ reference price − 1) × 100%. Keep ranges as ranges. Compare subsequent changes in holdings, profit expectations and risks. Check whether the same terms are available now.
5. Test a manager’s calls against all identifiable comparable calls from public release dates, including misses. Use a fixed horizon and benchmark. Keep the track record unverified if the record is selective. A nearby entry price can prioritize research. It cannot clear a purchase.

Give recent purchases near our price by investors with a verified, relevant record of beating their benchmark priority among otherwise similar ideas. Show what they said, how much they actually committed, whether they still hold it and whether we can get comparable terms. A quarterly trading range cannot prove their cost. Use this evidence to break ties only after every purchase check passes.

## How to follow each one

### Real-time alerts (fastest)

EDGAR has a free feed for every filer. Add these to an RSS reader app that sends phone notifications, and you'll hear about a new Pershing filing within minutes.

| What | Feed address |
|---|---|
| All Pershing Square Capital Management filings | `https://www.sec.gov/cgi-bin/browse-edgar?action=getcompany&CIK=0001336528&type=&dateb=&owner=include&count=40&output=atom` |
| Ackman's personal filings (Form 4s) | `https://www.sec.gov/cgi-bin/browse-edgar?action=getcompany&CIK=0001056513&type=&dateb=&owner=include&count=40&output=atom` |

To follow a different investor, replace the CIK number with theirs (find it with the EDGAR search below). To get only one form type, put it after `type=`, for example `type=SC+13D`.

Also check [Pershing Square Inc.](https://www.sec.gov/edgar/browse/?CIK=2026053) for consolidated 13F holdings. Its [September 2026 report](https://www.sec.gov/Archives/edgar/data/2026053/000117266126005427/xslForm13F_X02/infotable.xml) includes portfolio stocks. Do not double-count them across related managers.

### Weekly digest

A scheduled weekly check (Saturday mornings) summarizes any new Pershing filings, with prices when the filing lists them, and gives new holdings a quick first look against the checklist.

### 13D and Form 4 (SEC EDGAR)

1. Go to sec.gov/edgar/search.
2. Search the investor's firm. For Ackman: **Pershing Square Capital Management** (CIK 0001336528). Also search CIK 0002026053 and check the filer name on that date.
3. Filter form types to **SCHEDULE 13D** and **4**.
4. Open a filing. The trade table with dates, shares and prices is usually in an exhibit near the end.

To get alerts instead of checking by hand, use the RSS feed on the firm's EDGAR page, or a filing-alert service.

### ARK trade emails

1. Go to ark-funds.com/trade-notifications.
2. Accept the site notice and choose your cookie setting.
3. Enter your email and name.
4. Check only **Trade Notifications for ARK's actively managed ETFs**.
5. Click **Submit**.

Emails arrive after the market closes, on days ARK trades.

### 13F (quarterly holdings)

Same EDGAR search, filtered to **13F-HR**. Filing deadlines are about February 14, May 15, August 14 and November 14.

## Watch-outs

- **Publication can lag.** A disclosure can be days old, and popular moves get priced in quickly. For activist 13Ds, stocks rose 7-8% on average over the 20 trading days around the filing, much of it before the filing appeared. Those gains didn't reverse over the next year (Brav et al., 2008).
- **You see sells late too.** A 13F won't show an exit until the next quarter's filing.
- **Smaller stakes may be hard to see.** An investor can disclose a position voluntarily even without a 13D filing obligation.
- **13Fs leave things out.** They omit short stock positions and many foreign listings. Some listed options appear without enough information to reconstruct the trade.
- **Copying 13Fs hasn't worked lately for Pershing.** A simulation that copied Pershing's 13Fs on each filing date lost 2.4% over the year to November 2026, while SPY gained 7.5%.

## TipRanks (tipranks.com): how current it is

TipRanks repackages the public filings above, so it is no faster than they are. Its value is convenience: it ranks insiders, analysts and funds by track record, and screens for unusual insider buying across many stocks.

| What it shows | How current | Why |
|---|---|---|
| Analyst ratings | Near real time | Most appear when picked up; a few are held for manual review |
| Company insiders (Form 4) | About 0-2 business days | Insiders file within 2 business days; TipRanks scans SEC filings |
| Hedge funds (13F) | 45 to 135 days old | Updated quarterly as 13Fs arrive, up to 45 days after quarter end |
| Members of Congress | Up to 45 days | Same congressional reports as above |
| Individual investors ("Top Investors," Crowd Wisdom) | Close to real time | From users who link brokerage accounts; anonymized ordinary investors, not professionals |

**Verdict.** Not worth paying for to follow trades: 13Ds and Form 4s are faster straight from EDGAR, and the only near-real-time data (retail crowd activity) is the weakest signal. The free tier is useful for checking analyst ratings and spotting unusual insider buying. Treat anything found there as an idea for the checklist, not a signal.

## Dub (dubapp.com): how it works and whether it's real

**What it is.** A copy-trading app. You open a brokerage account with Dub, pick a portfolio, and turn on Auto-Copy. When that portfolio changes, your account trades the same way, scaled to your investment.

**Is it real?** Yes, it's a regulated business, not a scam.
- Broker: dub Financial, LLC, SEC-registered broker-dealer, FINRA and SIPC member (CRD 316477). Trades clear through Apex Clearing.
- Adviser: dub Advisors, LLC, SEC-registered investment adviser since November 2021.
- Parent: DASTA Inc. Raised $47M in total, including a $30M Series A.
- Accounts carry SIPC protection up to $500K. That covers a failed broker, not investment losses.

**How the "hedge fund" and "politician" portfolios really work.** They are built from the same public filings listed above: 13Fs for funds, congressional reports for politicians. So they carry the same delays. Dub itself acknowledges the limits of 13F data: the delay, long positions only, and some securities left out. Trades run when Dub's portfolio updates, not when the investor actually traded.

**Other portfolio types.** Creators from X, YouTube and SeekingAlpha, themed portfolios, and "Premium" strategies run by dub Advisors. Creators are not your advisers.

**Cost.** A membership fee, plus strategy fees on some portfolios. Displayed returns don't include the membership fee. Fortune reported $10/month or $90/year at the time of its Series A.

**Red flag: Massachusetts fine (March 2026).** Massachusetts fined dub Advisors $500,000, censured it and ordered restitution. The reason: an ad touting a politician portfolio's "+7.77% today" gain used intraday numbers, had no date and buried its disclosures. Dub kept running it as a paid ad, spending about $130K, including for at least 11 days after its own compliance chief ordered it stopped.

**Verdict.** Dub is legitimate, but its "copy Ackman" or "copy Pelosi" portfolios aren't faster than tracking the filings yourself. They automate the copying and add a fee. The delay problem doesn't go away, and its own marketing has overstated results.

## Sources

- [SEC on Form 4 and codes](https://www.sec.gov/files/forms-3-4-5.pdf)
- [Form 4 with weighted average prices](https://www.sec.gov/Archives/edgar/data/1801169/000196272926000004/xslF345X06/wk-form4_1786750010.xml)
- [SEC on Form 13F](https://www.sec.gov/rules-regulations/staff-guidance/frequently-asked-questions/frequently-asked-questions-about-form-13f)

- [SEC fact sheet on 13D and 13G deadlines](https://www.sec.gov/files/33-11253-fact-sheet.pdf)
- [SEC RSS feeds](https://www.sec.gov/about/secrss.shtml)
- [Brav et al., Hedge Fund Activism (2008)](https://law.duke.edu/sites/default/files/centers/gfmc/session_3/2_brav_et_al-hedge_fund_activism-2008.pdf)
- [ARK trade notifications](https://ark-funds.com/trade-notifications)
- [Pershing Square 13F replication (financialtechwiz)](https://www.financialtechwiz.com/investors/bill-ackman-pershing-square/)
- [TipRanks FAQ: rating and hedge fund update timing](https://www.tipranks.com/faq)
- [TipRanks insider trading data](https://www.tipranks.com/news/labs/the-best-insider-trading-website-as-insider-sales-surge)
- [TipRanks individual investor sentiment (FA Magazine)](https://www.fa-mag.com/news/tipranks-harnesses-wisdom-crowd-new-investor-sentiment-feature-48675.html?print)
- [Dub website](https://web.dubapp.com/)
- [Dub on the App Store](https://apps.apple.com/app/1598920501)
- [Massachusetts consent order against dub Advisors](https://www.sec.state.ma.us/divisions/securities/download/2025-0072-Dub-Advisors-Consent-Order.pdf)
- [Dub $30M Series A (citybiz)](https://www.citybiz.co/article/689017/dub-raises-30m/)
- [Dub pricing (Fortune)](https://fortune.com/article/copy-trading-dub-30-million-series-a-notable-capital-neo/)

_Not personal financial advice._
