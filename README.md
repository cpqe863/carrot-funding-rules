# carrot funding rules: Drawdown, Payouts, Bots, Breaches and How to Pick a Plan

CarrotFunding’s current rules suit traders who want freedom over entries, strategies and holding times, but the two equity limits are unforgiving. There is no time limit, no minimum trading days and no consistency or Best Day Rule. In return, your equity cannot touch either loss limit—even for a moment and even because of an open trade. A breach closes everything, ends the account permanently and, on a funded account, forfeits payout eligibility.

The rules below apply to challenges bought from **28 October 2026**. Older challenges keep most of the rules they were sold with, but every account now uses the rolling 24-hour Daily Loss Limit.

One more distinction matters before anything else: both challenge and funded accounts are **simulated**. Prices and fills follow Hyperliquid’s live order book, while payouts are real and paid in USDC. You are trading the firm’s simulation, not putting a funded margin account of your own on Hyperliquid.

*Disclosure: I may earn a commission if you buy through links in this article. My readers’ interest is best served by getting the drawdown pair, profit split and payout cap right the first time, because challenge fees are non-refundable except for a narrow identity-verification case.*

## Carrot Funding packages, sizes and prices

CarrotFunding’s current system is better understood as a **challenge builder**, not one fixed package per account size. The official choices are:

| Option | Choices available |
| --- | --- |
| Challenge format | 1-Phase or 2-Phase |
| Account size | $5,000, $10,000, $20,000, $50,000 or $100,000; $200,000 listed as coming soon |
| Maximum Loss / Daily Loss Limit | 3% / 3%, 6% / 3% or 8% / 4%, selected as a pair |
| Profit split | 60%, 80% or 90% |
| Lifetime payout cap | None, 10% of account size or 20% of account size |
| Leverage | Up to 5×; a higher maximum-leverage add-on is listed as coming soon |

That flexibility changes the price. More drawdown generally costs more, a higher profit split can cost more, and accepting a lifetime payout cap can reduce the fee. Consequently, there is no single honest “Carrot Funding 100K price” without knowing the configuration.

The table below combines the complete official structure with published reference prices captured in late November and December 2026. Treat the dollar figures as reference points, not guaranteed quotes for every custom setup. Confirm the final amount in checkout before paying.

| Configuration | Published reference fee | What it means | Buy |
| --- | ---: | --- | --- |
| $5K 2-Phase, 3% / 3%, 60% split, 10% payout cap | $11 | Lowest-cost documented setup, but the $500 lifetime cap closes the account once reached | [ Open the $5K challenge options](https://app.carrotfunding.io/join/CASH10) |
| $10K 1-Phase reference preset | $79 one-time | 10% target and 3% / 3% limits in the documented preset | [ Check the $10K 1-Phase configuration](https://app.carrotfunding.io/join/CASH10) |
| $50K 1-Phase reference preset | $339 one-time | 10% target and 3% / 3% limits in the documented preset | [ Check the $50K 1-Phase configuration](https://app.carrotfunding.io/join/CASH10) |
| $100K 1-Phase reference preset | $549 one-time | 10% target and 3% / 3% limits in the documented preset | [ Check the $100K 1-Phase configuration](https://app.carrotfunding.io/join/CASH10) |
| Higher-spec $100K 1-Step setup | $829 documented | A more flexible configuration; do not assume it has the same limits as the $549 preset | [ Compare $100K 1-Step settings](https://app.carrotfunding.io/join/CASH10) |
| $100K Standard 2-Phase reference preset | $309 one-time | Documented with 5% then 10% targets and 6% / 3% limits | [ Open the $100K Standard 2-Phase setup](https://app.carrotfunding.io/join/CASH10) |

If you use my join link, check the order summary rather than assuming that a discount code embedded in a URL or remembered from an older promotion will reduce the price. The plan settings and final fee shown before payment are what count.

## Profit targets are simple; the second phase deserves attention

A **1-Phase Challenge** needs a 10% profit target. A **2-Phase Challenge** needs 5% in Phase 1, then 10% in Phase 2. Both phases have the same equity limits and neither has a time limit.

| Account size | 1-Phase target | 2-Phase Phase 1 | 2-Phase Phase 2 |
| ---: | ---: | ---: | ---: |
| $5,000 | $500, reaching $5,500 | $250 | $500, reaching $5,500 in the phase table |
| $10,000 | $1,000, reaching $11,000 | $500 | $1,000 |
| $20,000 | $2,000, reaching $22,000 | $1,000 | $2,000 |
| $50,000 | $5,000, reaching $55,000 | $2,500 | $5,000 |
| $100,000 | $10,000, reaching $110,000 | $5,000 | $10,000 |

The official phase table is the useful check here. For example, its $10,000 row shows $10,500 as the Phase 1 passing balance and $11,000 as the Phase 2 passing balance. Do not budget Phase 2 as merely another 5% because you are more familiar with firms that use 5% twice.

Once funded, there is **no profit target**. There is also no activation fee listed in the reviewed account terms.

Passing is not the end of the requirements. Funded accounts require identity verification once, before activation; current payout terms describe this as due within 30 days of passing. Complete it promptly and use a payout wallet you control. CarrotFunding warns that it cannot recover USDC sent to an incorrect address you supplied.

## Maximum Loss: fixed during the challenge, trailing-but-capped once funded

You choose one of three Maximum Loss / Daily Loss Limit pairs:

- **3% / 3%:** on a $100,000 account, Maximum Loss is $3,000 and the daily amount is $3,000.
- **6% / 3%:** Maximum Loss is $6,000 and the daily amount is $3,000.
- **8% / 4%:** Maximum Loss is $8,000 and the daily amount is $4,000.

The percentages for Daily Loss Limit and Maximum Loss are based on the **Starting Balance**, not your current balance or a moving equity peak.

During Evaluation and Verification, the Maximum Loss Limit is static:

> Maximum Loss Limit = Starting Balance − Maximum Loss amount

On a $100,000 account with 6% Maximum Loss, that line remains **$94,000** throughout the challenge. Making $20,000 does not raise it to $114,000. That is good news after a profitable run, because your maximum-loss room does not shrink.

Open positions count. The limits apply to equity, which is closed-trade balance plus unrealized profit or loss. If equity touches the limit, that is already enough. You do not have to finish the day below it, close the position or receive a warning first.

### Funded accounts use a Loss Floor instead

After funding, Maximum Loss becomes a **Loss Floor**. The floor rises as your best closed-balance result improves, with withdrawals treated as though that money were still in the account. It never falls, and it stops rising when it reaches your Starting Balance.

This official $100,000 example with 6% / 3% limits is easier to understand step by step:

| Stage | Balance | Withdrawn so far | Loss Floor | Available before profit split |
| --- | ---: | ---: | ---: | ---: |
| Account becomes funded | $100,000 | $0 | $94,000 | $0 |
| Balance reaches $102,000 | $102,000 | $0 | $96,000 | $2,000 |
| You withdraw $2,000 | $100,000 | $2,000 | $96,000 | $0 |
| Balance reaches $104,000 | $104,000 | $2,000 | $100,000, now locked | $0 |
| Balance reaches $108,000 | $108,000 | $2,000 | $100,000 | $2,000 |
| You withdraw $2,000 | $106,000 | $4,000 | $100,000 | $0 |
| Balance falls over three days to $103,000 | $103,000 | $4,000 | $100,000 | $0, but account remains active |

The last row explains why Carrot calls the retained profit a cushion. In that example, the money between $100,000 and $106,000 belongs to the account’s buffer. A later losing sequence eats that buffer first instead of immediately pushing you into the Loss Floor.

The Daily Loss Limit still runs alongside it. The **higher** of the two equity limits is the one you will hit first.

## Daily Loss Limit: the rolling window catches traders who are used to midnight resets

From 28 October 2026, every account uses a rolling 24-hour Daily Loss Limit. There is no 00:00 reset.

The calculation is:

> Daily Loss Limit = highest Closed Balance during the last 24 hours − fixed daily amount

“Closed Balance” means balance from closed trades. Unrealized profit does not raise the reference. Unrealized loss can, however, push equity down into the limit.

On a $100,000 account with a 3% daily amount:

- Highest Closed Balance in the last 24 hours: $104,000
- Fixed daily amount: $3,000
- Daily Loss Limit: $101,000
- Static challenge Maximum Loss Limit: $94,000
- Applicable limit: **$101,000**, because it is higher

If an open position moves against you until equity touches $101,000, the account breaches. It does not matter that $94,000 is still far away or that the position might later recover.

The old peak also does not disappear simply because you closed a loser. After reaching $104,000, suppose you close trades and your Closed Balance becomes $102,000. The limit can remain $101,000 while the $104,000 high is still inside the 24-hour window. Once that high expires, if $102,000 is then the highest Closed Balance in the window, the limit moves down to $99,000.

Withdrawals need special care. Payouts do not count as trading losses, but Carrot’s own example adjusts the reference for money withdrawn. After a balance high of $108,000 and a $2,000 payout, the example treats the relevant high as $106,000, producing a $103,000 Daily Loss Limit. A fall to $103,000 within the same 24-hour period would breach; the same fall spread over three days might not, because older reference balances drop out.

This is the single best reason to review your dashboard’s current limits after every payout rather than doing mental arithmetic from a screenshot taken yesterday.

## What a breach actually does

When equity touches either limit:

1. Trading access is revoked immediately.
2. Open positions are closed and pending orders are cancelled.
3. The account is permanently disabled; breaches are final, with no reset.
4. A funded account that breaches is not eligible for a payout.
5. The breach is recorded on the challenge NFT when it next refreshes.

That NFT is part of Carrot’s on-chain performance record. It does not make your simulated balance an on-chain brokerage balance, and it does not protect a payout after a breach.

## Payout rules: first payout is easy, later payouts have a threshold

Payouts are available on demand once eligible. The minimum is **100 USDC**. Published payout terms say delivery is usually within 24 hours, with up to 30 days allowed if checks are needed. USDC payout details and network choices should be confirmed in the dashboard before requesting.

The amount available is not simply your account profit after the split.

**For your first payout**, you can withdraw profit above Starting Balance. On a $10,000 account with balance of $10,400, the available amount before split is $400. At an 80% split, you receive $320 and CarrotFunding keeps $80.

**For later payouts**, the account must be above Starting Balance plus the Maximum Loss amount. On a $100,000 account with 6% Maximum Loss, that reference line is $106,000. A balance of $105,000 does not provide withdrawable profit for a later payout, even though it is above Starting Balance. Open losses can also reduce what is available.

Your chosen profit split—60%, 80% or 90%—applies to the payout. The figures in the rulebook’s “available to withdraw” calculations are before that split.

### The payout cap is not just a discount box

A lifetime cap can be:

- None
- 10% of account size
- 20% of account size

When the cap is reached, **the account closes**. It is not a pause, and it does not merely remove your profit split on future withdrawals.

On a $5,000 account, a 10% cap means $500 of lifetime payouts. That can be a perfectly sensible way to buy a cheap, small experiment. It is a poor choice for someone whose real goal is to build a long-lived funded account with a large retained cushion.

## Bots, APIs and AI tools: allowed, but not without limits

The current rulebook explicitly allows **bots, APIs and AI tools**, alongside grid trading, swing trading and scalping. The official rules also say news trading and weekend holding are allowed.

The marketing sentence is not the whole compliance picture. Carrot’s Terms contain additional restrictions that a rules summary focused only on the headline permissions can miss:

- Terms clause 9.8(d) bans automated software, high-frequency algorithms, AI or mass-entry tools that **confer an unfair advantage**.
- Terms clause 9.14 allows the firm to prohibit behavior even if it is not explicitly listed.
- Repeatedly using very short trades to exploit price-feed or execution delays is forbidden.
- Position sizes that are materially disproportionate to your prior trading activity can be challenged under the terms, even though there is no published “risk per trade” percentage.
- The terms also address extreme overleveraging, one-sided exposure and account flipping.

So “bots are allowed” is accurate, while “any bot strategy is automatically safe” is not. If you plan to run a latency-sensitive, high-frequency or unusually aggressive system, get written clarification before putting it into an evaluation.

Platform access is narrower than a general API permission might suggest. Trading is through the **CarrotFunding terminal**, with execution following Hyperliquid’s fully on-chain central limit order book. MT5, cTrader and NinjaTrader are not listed as supported platforms. APIs are named as allowed, but no public retail trader API documentation was identified in the reviewed materials. Do not buy a challenge on the assumption that you will immediately connect a particular third-party copier or platform.

Copy trading is not clearly approved as a blanket category. Trading for other people, account management and third-party access are prohibited. Sharing strategies to game evaluation rules and coordinated trading across related accounts can also lead to penalties. Copying signals from another person is therefore not something to treat as safe merely because the words “copy trading” are absent from one ban list.

## Hedging and related-account rules are easy to violate accidentally

You may not hold opposite positions on the same asset across your own or related accounts. You also may not hedge Carrot positions by opening an opposing position on another exchange, DEX or prop firm.

Related accounts are defined broadly. Accounts sharing a device, IP address, wallet, payment method or household can be treated as one trader for hedging rules unless shown to be operated independently.

Practical examples of risky behavior include:

- Shorting an asset on a Carrot account while your partner in the same household holds a related long account.
- Opening a short on another exchange specifically to offset a long position at Carrot.
- Letting someone else access your account to manage trades for you.
- Coordinating trades with linked accounts in a way that looks designed to game the evaluation.

Penalties are not limited to deleting one trade. They can include excluded trades, a failed challenge, account termination and lost payouts. VPNs, proxies and other masking methods cannot be used to access the service from a restricted country. A wallet change, new device or new country can also lead to re-verification before a payout.

## The trading freedoms are real, including the 15-second exception

| Rule | Current position |
| --- | --- |
| Time limit | None |
| Minimum trading days | None |
| Inactivity rule | None |
| Best Day Rule / consistency rule | None |
| Stop-loss requirement | None, although Carrot advises using one |
| Risk per trade percentage | None published |
| News trading | Allowed |
| Weekend holding | Allowed |
| Grid, swing and scalping | Allowed |
| Positions held under 15 seconds | Profits do not count; losses still count |
| Profit target | Active only in the challenge; none once funded |

The 15-second rule deserves more than a footnote. A position closed with a profit after 12 seconds can contribute loss on the downside while contributing nothing to your target on the upside. It is not an account breach by itself, but repeatedly using ultra-short trades to exploit delays is separately forbidden.

Weekend holding is straightforward because Hyperliquid trades continuously. Your loss limits also continue operating through weekends and news releases. “News trading allowed” does not create a special drawdown buffer for spread widening, gaps or a fast adverse move.

Total exposure can be restricted even when your own position size is legal. Carrot sets instrument-level limits across its challenge and funded accounts based on liquidity, open interest and overall risk. Once an instrument reaches its cap, new orders that increase exposure on that side can be rejected. You can only reduce existing exposure there. The Trader Dashboard shows current instrument status.

Markets follow Hyperliquid’s listings and include crypto plus various forex, commodity, stock and index instruments in the documented offering. Availability of particular presets and assets can differ, so check the instruments offered in your chosen configuration rather than assuming every advertised market class is selectable on every challenge.

## Which loss pair and payout options make sense?

### Choose 3% / 3% when your strategy is naturally tight

This pair gives you the smallest Maximum Loss buffer, and the daily amount equals the total amount. It can suit a trader who already works with small, tightly controlled losses and rarely gives back open profit.

It is less forgiving for a beginner simply because the account looks cheaper. First-payout withdrawal also needs thought. Carrot’s own rulebook notes that on a 3% / 3% account, taking a full 2% first payout can leave only 1% of room above the Loss Floor. A smaller withdrawal may preserve more useful room.

### The 6% / 3% pair is the easier configuration to understand

The $6,000 static challenge Maximum Loss on a $100,000 account provides separation between the two limits on ordinary days, while the $3,000 rolling daily amount remains the constraint you must watch continuously. It is not automatically the best value, but it is less compressed than 3% / 3%.

### The 8% / 4% pair buys room, not immunity

The larger Maximum Loss can help strategies with wider normal swings. The daily amount rises to 4%, but it is still checked continuously against equity and still references the rolling highest Closed Balance. Pay for this option because your position sizing and trade history justify it, not because “8% drawdown” looks large in an advertisement.

Across all three pairs, decide these four questions before comparing fees:

1. Can my strategy survive the rolling daily limit during its normal worst 24-hour sequence?
2. Do I want 60%, 80% or 90% split enough to pay for it, and does it change my withdrawal behavior?
3. Is a lifetime payout cap compatible with wanting a long-term account?
4. Does my strategy genuinely need higher than 5× leverage? The higher Hyperliquid-max leverage add-on is still listed as coming soon.

## Older accounts are a different contract

If you bought before 28 October 2026, do not overwrite your original dashboard terms with the new marketing summary.

You keep the rules you were sold, including the previous reset-after-payout behavior. The one universal change is the move from the midnight-reset Daily Loss Limit to the rolling 24-hour window from 28 October 2026. Challenges bought on or after that date follow the current rulebook, including its funded Loss Floor and profit-cushion withdrawal structure.

This distinction matters when reading reviews. An article written before the upgrade can correctly describe the old account and still be wrong for a new purchase.

## Costs, refunds and the risks beyond the written rules

Challenge fees are non-refundable whether you pass, fail or never trade. The documented exception is narrow: you pass, but cannot complete identity verification for reasons outside your control, and an alternative verification check also fails. Losing a challenge, disliking the rolling daily limit or discovering that your bot setup is too aggressive are not fee-refund grounds.

There are also counterparty and operating-history considerations. Carrot opened to the public on 12 May 2026, moved from gTrade pricing to Hyperliquid in August 2026, and runs simulated accounts while making real USDC payouts. That makes the firm’s transparency, vault operations and payout process part of your risk assessment, even though your trades themselves are simulated.

One dated figure is worth knowing, with its date attached: an independent review citing Carrot’s own transparency snapshot reported a vault net asset value of **$37,424 on 26 September 2026**. That is not a claim about the vault’s value today, and a three-month-old snapshot should never be used as current coverage. It is a reason to inspect Carrot’s live transparency data before scaling up, rather than relying solely on the size of the simulated account you can purchase.

Trustpilot feedback reviewed on 27 September 2026 showed a 4.6 TrustScore from only 25 reviews, with no public denied-payout complaint identified by that review. The feedback sample was positive but small. Neither a small sample nor a single transparency snapshot proves how the operation will behave under a much larger payout load.

If you are ready to buy, use the configuration—not the headline account size—as your unit of comparison:

[👉 Go to CarrotFunding and build the challenge configuration you just checked](https://app.carrotfunding.io/join/CASH10)

Before payment, run through this final screen in your cart:

- **Format:** 10% once, or 5% followed by 10%.
- **Loss pair:** the exact 3% / 3%, 6% / 3% or 8% / 4% numbers in dollars.
- **Split and cap:** whether you chose 60%, 80% or 90%, and whether your lifetime payout cap is none, 10% or 20%.
- **Total fee:** the amount actually shown at checkout, remembering it is non-refundable in normal circumstances.
- **Strategy fit:** no cross-account or external hedging, no third-party account management, compliance with the 15-second profit rule, and automation that does not cross into unfair-advantage or delay-exploitation territory.

For most readers comparing rules rather than hunting only for the lowest ticket, a **6% / 3% configuration without a payout cap** is the cleanest starting point to investigate: the static challenge loss limit is separated from the daily limit, and later withdrawals are not governed by a cap that closes the account. It is not the right choice for everyone, and it is not a guarantee of payout. It is simply easier to manage deliberately than an account where one profitable withdrawal leaves almost no cushion above the next equity line.
