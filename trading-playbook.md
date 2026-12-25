# Short-Term Trading Playbook

Rules for trades held days to weeks. This is a separate strategy from long-term investing, which follows the [Stock Buy Checklist](stock-buy-checklist.md).

Last updated: 2026-12-25

## Ground rules

- **Separate money.** Trade from a fixed trading account, kept apart from long-term holdings. A sensible cap is 10% of your investable money (a judgment call, not a sourced rule).
- **Risk 1% per trade.** Size for a planned loss of 1% of the trading account at the stop. A price gap or poor fill can cost more.
- **Write the plan first.** Entry, stop, target and what would prove the trade wrong are set before you buy, while you are thinking clearly and before money and emotion get involved.
- **Log every trade** in the [trade log](trade-log.md), on the day of the entry.
- **Event trades are real trades under these rules.** News- and calendar-driven trades (year-end tax-loss rebounds, conference headlines) use at most 3% of funded capital, inside the 10% trading cap and never added to it, with the 1% planned loss per trade and every rule below. Log each one the day it opens with its costs and the S&P 500 and sector over the same dates; names below the $10B size floor or thinly traded are observation only. After every 20 closed trades, read the log: average win ÷ average loss, share of winning trades, largest run of losses, result against holding SPY over the same days, and whether every entry and exit followed the rules.

## Where ideas come from

- Real-time filing alerts for 13Ds and Form 4s (see [Tracking Investor Trades](tracking-investor-trades.md)).
- The weekly Pershing filings digest and ARK's daily trade emails.
- An alert is a reason to look, not a reason to buy.

## Attention and momentum watch

For emerging themes such as quantum computing, keep a watch entry separate from a long-term valuation. A large price move or crowded news cycle is a reason to investigate. The entry rules below still apply.

- Record the original catalyst, release time, price before the news and the next event. Count independent sources separately from reposts. Flag sponsored claims, promotions, financing and shares that could be sold into the rally.
- Compare recent trading volume with a prior baseline, share performance with a broad fund and peers, and the move with the stock’s usual swings. Exclude shortened sessions or compare equal trading hours. Distinguish a new advance from a rebound after a larger decline.
- Write what would show that interest is fading, where to exit and when the idea expires. If the news is stale, the price has already run too far, liquidity is poor or the planned payoff is inadequate, watch only. No averaging down or converting a failed trade into an investment.
- Log both good and bad outcomes after costs before treating a signal as reliable. The [SEC’s hot-stock alert](https://www.investor.gov/introduction-investing/general-resources/news-alerts/alerts-bulletins/investor-alerts/investor-alert-thinking-about-investing-latest-hot-stock-understand-significant-risks-short-term) and [research on momentum reversals](https://www.nber.org/papers/w20439) describe the risks.

## Before you enter

1. **Catalyst.** Why should this move in days or weeks? Write it in one sentence.
2. **Don't chase.** Compare today's price with the price when the news came out. If it has already moved more than half of your target, skip it.
3. **Earnings date.** Don't hold through an earnings report unless the report is the trade.
4. **Liquidity.** Market cap above $10B and a tight bid/ask spread, so you can get in and out at fair prices.
5. **Stop.** Set it at about 2x the stock's normal daily move below your entry. "Normal daily move" is the 14-day average true range (ATR), shown on most charting sites.
6. **Target.** At least 2x the distance from entry to stop.
7. **What proves you wrong.** Write the exit signal and name its type: price (the stop), fundamentals (for example, the catalyst falls through or earnings slow), time (the deadline for the catalyst), or a combination. Exit when any named signal hits.
8. **Size.** Shares = (1% of trading account) / (entry price - stop price).
   - Example: $20,000 account, so $200 risk. Entry $50, stop $46, so $4 risk per share. Buy 50 shares ($2,500).

## Managing the trade

- Enter with a limit order and place the stop order right away.
- Never loosen an exit signal after you enter: not the stop, the deadline or the fundamental test. Tightening to lock in gains is fine. Moving the goalposts turns conviction into denial.
- A stop is a trigger, not a guaranteed price. A stock can open well below it.
- Time stop: if the catalyst hasn't played out in about 3 weeks, exit.
- Never add to a losing trade.

## Options

An option is a contract on 100 shares. A call is the right to buy at a set price (the strike) until a set date (expiry); a put is the right to sell. Options are trades under this playbook, even ones that expire years out. They never count as long-term holdings.

### Allowed and not allowed

| Allowed | Not allowed |
|---|---|
| Buying calls or puts | Selling calls without owning the 100 shares (loss has no limit) |
| Selling a covered call, only on trading-account shares you are happy to sell at the strike | Selling calls on long-term holdings (caps the upside the checklist is holding for) |
| | Options that expire within 30 days, including same-day options |

### Before you enter

1. **Catalyst and earnings.** Same as for shares. Options cost more before known events (earnings, filings, Fed days) and lose that extra value after. Don't buy right before one unless the event is the trade.
2. **Expiry.** At least 60 days out, and at least twice as long as your thesis deadline. Being right after the contract expires pays nothing. Time decay speeds up in the last 30 days.
3. **Strike.** Pick one the stock is likely to reach: delta 0.5 to 0.7 (at or slightly below today's price for calls). Skip far-off "lottery" strikes with delta under 0.3.
4. **Breakeven.** Write down the price the stock must reach by expiry (strike + price paid for a call) and the % move that takes. If the move is bigger than your target, skip the trade.
5. **Liquidity.** Open interest of at least 1,000 contracts and a bid/ask gap no wider than 5% of the option's price.
6. **Size.** The whole price paid is the risk, because an option can go to zero. Total paid = at most 1% of the trading account.
   - Example: $20,000 account, so $200 at risk. One contract at $24.35 costs $2,435, too big. The trade only fits in an account of $243,500 or more.

### Managing the trade

- Enter with a limit order near the middle of the bid and ask, as a day order. Never use market orders.
- Exit at your target, or when the catalyst fails, or with 30 days left to expiry, whichever comes first.
- Don't use stop orders on options: wide gaps between bid and ask trigger them at bad prices. The size rule above is the stop.
- Never add to a losing option or roll it to a later date to avoid taking the loss.

### Taxes (US)

- The wash sale rule covers options on the same stock: a loss on shares followed by buying calls within 30 days counts.
- Selling calls on shares you own can change how long the shares count as held for tax purposes. Check before selling one.

## Check the math

- With average wins twice average losses, 1 win in 3 breaks even before costs. Fees and poor fills raise the required win rate.
- Expectancy per trade = (win rate x average win) - (loss rate x average loss).
- After 20 trades, if expectancy is negative, stop trading and review what went wrong.

## Taxes (US)

- Gains on positions held a year or less are taxed as ordinary income.
- Wash sale rule: if you sell at a loss and buy the same stock within 30 days before or after, you can't deduct that loss yet.
- Trading inside a retirement account avoids yearly tax on gains, but losses there can't be deducted.

## What the evidence says

- **Activist 13D filings:** stocks rose 7-8% on average over the 20 trading days before and after the filing, much of it before the filing appeared, and the gains didn't reverse over the next year (Brav, Jiang, Partnoy and Thomas, 2008).
- **Active trading in general:** individual investors who traded the most did worse than those who traded less (Barber and Odean, 2000).
- **Retail option buyers:** small investors favored cheap weekly options with average bid/ask gaps of 12.6% and lost money on average (Bryzgalova, Pavlova and Sikorskaya, 2023). Around earnings reports, their buying pushed option prices up, and they lost 5-9% on average, 10-14% before the most-anticipated reports (de Silva, Smith and So, 2025).

## Sources

- [Brav et al., Hedge Fund Activism (2008)](https://law.duke.edu/sites/default/files/centers/gfmc/session_3/2_brav_et_al-hedge_fund_activism-2008.pdf)
- [Barber and Odean, Trading Is Hazardous to Your Wealth (2000)](https://faculty.haas.berkeley.edu/odean/papers/returns/returns.html)
- [Bryzgalova, Pavlova and Sikorskaya, Retail Trading in Options and the Rise of the Big Three Wholesalers (Journal of Finance, 2023)](https://lbsresearch.london.edu/id/eprint/2827)
- [de Silva, Smith and So, Losing is Optional (Review of Finance, 2025)](https://www.gsb.stanford.edu/faculty-research/publications/losing-optional-retail-option-trading-expected-announcement)

_Not personal financial advice._
