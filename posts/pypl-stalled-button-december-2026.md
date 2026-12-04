---
title: "PayPal: A Stalled Button, Priced Like a Shrinking Company"
slug: pypl-stalled-button-december-2026
date: 2026-12-03
summary: "At about $59 (Nov. 30, 2026), PayPal is priced for its cash flow to shrink for a decade, to about 64% of today's. The button has stalled; the rest of PayPal is still growing."
author: Bobak Farzin
tags: [PYPL, dcf-fcff, Payments]
hero_ticker: PYPL
portfolio_update: true

# ── Agent-readable context (rendered as JSON-LD; invisible to humans) ──
agent_context:
  "@context": "https://explainvalue.ai/schema/v1/agent-context"
  "@type": "InvestmentThesisPost"
  ticker: "PYPL"
  company_name: "PayPal Holdings, Inc."
  method: "dcf-fcff"
  asof_date: "2026-11-30"
  publication_date: "2026-12-03"

  fair_value_usd_per_share: 92.83
  reference_market_usd_per_share: 59.16
  reference_market_source: "FMP close 2026-11-30"
  shares_outstanding_billion: 0.8307
  net_debt_usd_billion: 0.913

  valuation_inputs:
    base_cash_flow_usd_billion: 5.00
    base_window: "Four quarters to 2026-09-30: free cash flow less stock pay, with the cash flows of BNPL loans originated for sale taken out of operating cash flow ($6.66B); less three costs PayPal's earnings carry but that year's cash flow did not: loan losses ($671M before tax, in investing or inside the loan sales taken out), Singapore's minimum top-up tax (booked since 2025, $370M for 2025, first payable by 31 July 2027) and stock pay capitalized into software ($123M); and less the year's working-capital inflow ($494M, taxes taken out), left out as not earnings. Non-GAAP net income for the same four quarters was $4.85B."
    growth_path: "1.1% a year for five years, rising to 3% by year 15, then 3%: one common path set from historical outcomes."
    discount_rate: 0.088

  bad_cases:
    one_in_four_usd_per_share: 69.23
    one_in_ten_usd_per_share: 42.49
    definition: "Levels that the next five years' average cash flow stayed above in 3 of 4 and 9 of 10 training cases, for companies with histories as steady as PayPal's (0.82 and 0.56 of the base). Base rates, not forecasts."

  price_implied:
    growth_first_five_years: -0.0565
    discount_rate_market_weights: 0.0849
    path: "Cash flow falls about 6% a year for five years, keeps shrinking more slowly to a low of about 64% of today's in year 11, and is about 79% of today's in year 20."

  cross_method_agreement:
    dcf_fcff: 92.83
    consensus_target_median: 58
    takeover_offer_july_2026: 60.50
    notes: "Peer EV/EBITDA and P/E checks were skipped (peer multiples too dispersed); the owner judges them not applicable to this business. The Stripe-Advent offer was withdrawn on 2026-08-27; reporting attributes the walk-away to price."

  alternative_views_worth_raising:
    - anchor: "Count the year's working-capital inflow (base $5.49B)"
      delta_per_share_usd: 9.28
      detail: "About $102.11. Working capital, taxes taken out, added $494M in the base window, $511M in 2025 and $649M in 2024; left out because it is not earnings."
    - anchor: "Charge tax refunds that may have lowered the window's cash taxes"
      delta_per_share_usd: -4.70
      detail: "Up to about $250M, unsized: cash taxes without the 2017 transition tax were about $744M a year in 2024-25 and $486M in the base window. About $88.13 at the full $250M."
    - anchor: "Cash flow slips 3% a year for five years, then the common path"
      delta_per_share_usd: -24.15
      detail: "About $68.68, about 16% above the price: below the +30% bar."
    - anchor: "Cash flow never grows again"
      delta_per_share_usd: -25.27
      detail: "About $67.56, about 14% above the price: below the +30% bar."

  key_uncertainties:
    - "Branded checkout share loss: growth of 1-2% a year for four quarters against US online sales growth of 5% to 11%, while Apple Pay, Google Pay and Shop Pay charge merchants no extra fee."
    - "Regulatory reviews of the button's terms, no dates disclosed (10-Q, Q3 2026): Germany's Federal Cartel Office, since January 2023, on PayPal's contractual terms with merchants in Germany prohibiting surcharging and requiring parity presentation of PayPal relative to other payment methods; the UK FCA, since March 2026, under the Competition Act 1998, on provisions in PayPal's agreements with Visa and Mastercard relating to funding and use of the PayPal digital wallet."
    - "Profit trend: transaction margin +1-2% (about +1.3% counting losses on BNPL loans sold, which PayPal books in restructuring and other); non-GAAP operating income -1.9% over the four quarters to 2026-09-30, about -3% implied by 2026 guidance."
    - "Whether earnings hold: non-GAAP net income was $4.85B in the four quarters to 2026-09-30, down 6.6% from $5.20B a year earlier."
    - "Cash taxes rise from July 2027, when PayPal first pays Singapore's minimum top-up tax ($370M for 2025); the base already charges it."
    - "Funding mix: a card-funded payment leaves PayPal about $1.23 of $3.98; balance- and bank-funded ones leave most of it."
    - "Interest on customer balances, about $1.1B a year pre-tax, falls with rates."

  falsifiers:
    - "FY2026 (Q4 release, expected early February 2027): non-GAAP net income at or above $4,853M (the four quarters to 2026-09-30); equivalently Q4 2026 non-GAAP net income at or above $1,155M (Q4 2025)."

  source_artifacts:
    - kind: "cached_valuation"
      path: "/srv/shared-cache/valuations/PYPL/dcf-fcff.json"
      description: "dcf-fcff, cached 2026-12-03: $111.37 on a base of $5.99B, with lenders' credit losses ($671M) charged by the rule we now apply to every lender."
    - kind: "recheck"
      path: "claude_workers/worker4/pass2/rechecks/recheck_PYPL_2026-12-03.priced.json"
      description: "The owner's calls on the base, priced through the compute: stock pay capitalized into software ($123M), Singapore's top-up tax ($370M) and the working-capital inflow ($494M). $92.83 on $5.00B; bad cases $69.23 and $42.49."
    - kind: "research_note"
      path: "docs/explainvalue_biz/floor_rule_posts/PYPL/PYPL_cash_vs_earnings_bridge_2026-12-02.md"
      description: "Bridge from non-GAAP net income to the cash-flow base, FY2023 to the base window, from the filings: the charges and their sources."
    - kind: "replay"
      path: "claude_workers/worker6/pypl_cash_vs_earnings_2026-12-02/values_on_base_2026-12-03.py"
      description: "Replays the 2026-12-03 run's shape (ties $111.37 and the priced $92.83): the paths, the price-implied growth and the sensitivities."
    - kind: "research_log"
      path: "docs/explainvalue_biz/floor_rule_posts/PYPL/PYPL_research_log.md"
      description: "The filing quotes and arithmetic behind the post."
    - kind: "research_packet"
      path: "docs/explainvalue_biz/floor_rule_posts/PYPL/PYPL_bid_walkaway_2026-12-02.md"
      description: "Why Stripe and Advent walked away, with cited sources."
    - kind: "review"
      path: "docs/explainvalue_biz/floor_rule_posts/PYPL/PYPL_value_investor_review_2026-12-02.md"
      description: "A critique of the thesis from a value investor's point of view, written by the assistant on 2026-12-02. It argued that the uncharged base ($6.66B) ran well above PayPal's earnings; the charged base of $5.00B came out of that critique and the bridge."

  agent_guidance_for_readers:
    - "At the Q4 2026 print (early February 2027), test FY2026 non-GAAP net income against $4,853M (Q4 against $1,155M), and branded checkout growth against 1.5%."
    - "Track transaction margin and non-GAAP operating income each quarter: flat, or slipping a few percent a year? The price asks for about -6% a year in cash flow for five years."
    - "Ask how PayPal's funding mix is moving (balances and bank against cards), since it sets how much of each branded fee PayPal keeps."

  position:
    portfolio_weight_pct: 3.0
    entry_convention: "T+1 close"
    benchmark: "SPY (residual)"
---

<div class="stat-row">
  <div class="stat">
    <div class="label">Our value</div>
    <div class="value">About $93</div>
    <div class="sub">a share</div>
  </div>
  <div class="stat">
    <div class="label">Price</div>
    <div class="value">About $59</div>
    <div class="sub">close, Nov. 30, 2026</div>
  </div>
  <div class="stat">
    <div class="label">What the price asks</div>
    <div class="value">About −6% a year</div>
    <div class="sub">for five years, like PayPal's worst stretch</div>
  </div>
</div>

At about $59 a share, PayPal is priced to repeat the worst five years in its
history. The price requires its cash flow, after stock pay, to fall about 6%
a year for five years and keep shrinking, more slowly, to about 64% of
today's level. We think the company is worth more, and there are many
possible paths to that future cash flow.

We start from a cautious base: about $5.0 billion a year, close to PayPal's
own adjusted net income of $4.85 billion. That is well below the "at least
$6.5 billion" of adjusted free cash flow PayPal guides to. PayPal's figure is
before stock pay, and its cash-flow statement shows some real costs in
another place or more than a year late, so we charge them. We also don't
count a working-capital inflow as earnings (How we got to our value, below).
On that base our value is about $93, about 57% above the price. If cash
flow never grows again, the value is about $68, still above the price.

## How we found it

PayPal came out of our [screen](/blog/analyst-judgment-at-scale-december-2026). We value every company on
its own cash flow, grown along one common path set from history. Any
valuation has errors, so we only look at names where our value is at least
30% above the price. PayPal cleared that bar by a wide margin: our value
is about 57% above the price. We did an initial screen on the names and PayPal held up after looking at the structure of the business and the implied future path compared to the steady FCF history.

> **On pricing.** Prices are the 2026-11-30 close ($59.16), the snapshot we
> analyzed. We trade at the close on the day after we publish. PayPal's next
> results are expected in early February 2027; the date isn't announced yet.

## We stand on our own

| Method | Value a share | |
|---|---|---|
| Our model | About $93 | |
| Analysts' median target (41 analysts) | About $58 | Range about $36 to $92 |
| Stripe and Advent's offer, July 2026 | $60.50 | Dropped Aug. 27; no bid stands |
| Price, 2026-11-30 close | About $59 | |

Our view is not the consensus on this name, and we explain why below. The
only bidder, Stripe with the buyout firm Advent, walked away over price, as
reported. It set its offer from PayPal's price before the deal rumors, while
PayPal credited its own turnaround for the rise since (Axios). No report says
the buyers saw anything in PayPal's books that changed their minds.

## How PayPal fits into the payment chain

![PayPal's button is a toll booth in front of the card: what a merchant pays for a $100 online sale, by button, and where PayPal's fee goes](/static/blog/pypl-stalled-button-december-2026/payment_chain.png)

When you buy something online, the payment travels from your card's bank to
the merchant, and each party along the way takes a cut. PayPal's button sits
in front of the card, like a toll booth, and charges the merchant extra: on a
$100 sale, $3.98 at list price against about $3.20 for a plain card payment.
Apple Pay, Google Pay and Shop Pay charge merchants nothing extra for their
buttons; they make their money elsewhere.

That button is PayPal's old core: before eBay bought it in 2002, 61% of
PayPal's business came from payments on eBay. Merchants still pay the
premium because the shopper picks the button, not the merchant: drop PayPal,
and you lose the shoppers who won't type in a card. So the pressure shows up
as lost share, not lost merchants. Branded checkout grew only 1-2% a year for
four quarters while US online sales grew 5% to 11%, and PayPal now pays large
merchants incentives and joint marketing to keep its button prominent.

Regulators are looking at the terms behind that premium. Since January 2023,
Germany's competition authority has been examining PayPal's terms that stop
merchants in Germany from charging extra for paying with PayPal and require
them to present PayPal on an equal footing with other ways to pay. Since
March 2026, the UK's Financial Conduct Authority has been investigating
provisions in PayPal's agreements with Visa and Mastercard on funding and
use of the PayPal wallet. If either forces a change, the premium could
shrink faster.

How much of the toll PayPal keeps depends on how the shopper pays. If the
shopper pays by credit card, the card's bank takes about $2.60 and PayPal
keeps about $1.23. If the shopper pays from a PayPal or Venmo balance or a
bank account, PayPal pays only "nominal fees" (its annual report) and keeps
most of the $3.98.

### Around the button

In April, PayPal reorganized into three businesses: checkout, which is the
button; consumer financial services and Venmo; and payment services, which
includes Braintree. Two of the other parts feed the button, and one stands
apart.

**Venmo and balances feed it.** Venmo's person-to-person payments are usually
free; PayPal earns at the edges: instant transfers, the debit card, and
merchants paying for Pay with Venmo. The money people keep in PayPal and
Venmo accounts gives them a reason to press the button, and paying from a
balance makes it cheaper to run. PayPal also earns interest on those
balances: about $1.1 billion over the past year. Venmo is still small next to
its closest rival: its revenue, about $1.7 billion in 2025, is a fraction of
the $6.3 billion of gross profit at Block's Cash App.

**Buy now, pay later feeds it too, and the merchant pays.** The shopper pays
in four parts over six weeks, with no interest and no late fees. The merchant
pays 4.99% instead of 3.49%: $1.50 more on $100. On a loan that averages
about $50 for six weeks, that works like interest of about 26% a year, paid
by the merchant instead of the shopper. Affirm, a rival, says it earns
"larger merchant fees on 0% APR financing products", which help merchants
"increase conversion and average order value without resorting to
discounts." PayPal's loans are mostly interest-free; most of Affirm's bear
interest.

**Braintree stands apart.** It processes card payments for large merchants
without PayPal's name, so most of its fee passes to the card's bank and its
margins are thin. It grows about 10% a year, against 34% for Stripe in 2025.

So PayPal is weaker in each growing part, but not out of any of them.

The business is far from collapsing. In 2025 PayPal had $33.2 billion of
revenue, $15.5 billion of transaction margin (what is left after paying banks,
networks and losses) and $5.6 billion of free cash flow. It does not break out
profit by business. The closest it comes is that financial services are "now
more than 20% of transaction margin dollars and growing double digits."

## What the price asks

What we see here is a company that has generated free cash flow every year on
record. Over the last five years it made between about $4.2 billion and $6.8
billion a year, or $2.7 billion to $5.5 billion after stock pay.

The current price implies that our starting cash flow, about $5.0 billion,
falls about 6% a year for the next five years. It keeps shrinking, more
slowly, for six more years, to about 64% of today's, and only then grows
again. Twenty years out, it would still be about four fifths of today's.

That is about as bad as PayPal's worst five years on record. Its cash flow
after stock pay fell about 6% a year from 2018 to 2023, then jumped back the
next year.

It is possible that PayPal's best years are behind it, but given its history
we think a fall that steep, lasting that long, is unlikely.

Two other ways to read the price:

**Against history.** Across our research, one steady company in four saw its
next five years' cash flow average less than about 82% of where it started,
and one in ten less than about 56%. For PayPal, those bad cases are worth
about $69 and about $42, and today's price sits between them. They are base
rates across many companies, not forecasts for PayPal, but they say the price
already assumes worse than a 1-in-4 outcome.

**On cautious numbers.** Our starting point already charges the costs the
cash flow missed, and leaves out the year's working-capital inflow. What
different paths would be worth:

| If cash flow over the next five years... | Value a share |
|---|---|
| ...grows along our common path | About $93 |
| ...stays flat, then follows the common path | About $85 |
| ...slips 3% a year, then follows the common path | About $69 |
| ...stays flat, and never grows after that | About $68 |
| ...falls about 6% a year, as the price asks | About $57, about the price |

If cash flow stays flat for five years, the value still clears our +30% bar.
If it slips 3% a year, or never grows again, the value is still above the
price, but by less than our bar.

## What you have to believe

The core belief: branded checkout stalls but does not collapse, and the
rest of PayPal keeps profit dollars about level, so cash flow holds near
today's.

| Belief | Where it stands | Fine if | A problem if | When we'll know |
|---|---|---|---|---|
| Branded checkout stalls, doesn't shrink | +1% last quarter; 1-2% for four quarters; PayPal expects "similar 1% to 2%" for Q4 | Growth at or above 1.5% | Below zero for 4 quarters | Q4 results, early Feb 2027 |
| Profit dollars hold | Transaction margin +2% last quarter; about $15.7 billion expected for 2026 (+1.5%); operating profit slipping 2-3% as costs rise | Transaction margin flat or growing | Falling year on year for 4 quarters | Each quarter |
| The rest keeps growing | Venmo volume +14%, revenue up about 20% (2025); unbranded volume +8%; BNPL +25% | Venmo at double digits; Braintree growing without thinner margins | Volume grows while transaction margin shrinks | Each quarter |
| Earnings hold near today's level | Adjusted net income about $4.85 billion in the year to September 2026, against about $5.1 billion in 2025; our starting point is about $5.0 billion | 2026 adjusted net income of at least about $4.85 billion (the test below) | Below it, our starting point is too high: 10% lower, the value is about $83, still above our bar | Q4 results, early Feb 2027 |

**The upside we don't pay for.**
- Branded checkout recovers toward the market's growth.
- Venmo earns more per account.
- Buybacks below our value: PayPal retired about 11% of its shares in the
  last year, while our value holds the share count fixed.
- A buyer comes back; none stands today.

## What would make us wrong

One test, and the dates.
- **The test.** PayPal's 2026 adjusted net income must come in at or above
  about $4.85 billion, its level in the year we started from. Below it, our
  starting point is too high.
- **Where it stands.** Three quarters are already in, so the test comes down
  to the fourth: it needs about $1.16 billion, the same as a year earlier.
- **When.** PayPal reports the full year with its fourth-quarter results in
  early February, and has filed its annual report within a day of them.

What PayPal's own numbers say:
- Its guidance is for "at least $6.5 billion" of adjusted free cash flow.
  That measure is before stock pay and leaves out the same costs we charge,
  so we test earnings instead.
- One year proves little. A decline like the one the price asks would show
  in transaction margin and operating profit over several years.

| Date | What | What we watch |
|---|---|---|
| Early Feb 2027 (not yet announced) | Q4 2026 results; the annual report within a day | The test: about $1.16 billion of adjusted net income in Q4; branded checkout growth; transaction margin |
| 2027-02-03 | The new CFO starts | |
| By July 31, 2027 | PayPal's first payment of Singapore's minimum tax, for 2025 | Cash taxes rise by about $0.4 billion a year; our starting point already charges it |
| Each quarter of 2027 | Results | Transaction margin and operating profit: flat, or slipping a few percent? |
| No date disclosed | The German and UK competition reviews | A change that lets merchants charge extra for PayPal or show it less prominently, or that changes how cards fund the wallet |

## Position

We are starting with a 3% position. Three things shape it:

- **The stock moves with the market.** Over three years of weekly returns,
  its beta to the S&P 500 is about 1.1 (1.4 over five). Its swings, about
  38% a year, are 2.5 times the S&P 500's.
- **The business is sound, and in no hurry.** Cash flow is up over five
  years, and the parts beyond branded checkout are growing. PayPal has about
  no net debt, even counting the $2.5 billion of European customers' money it
  has set aside to fund loans, so it is under no financial pressure to act.
- **Much of the downside is already in the price.**
  - The price sits below the 1-in-4 bad case, about $69: one steady company
    in four saw its five-year cash flow average below about 82% of where it
    started.
  - The 1-in-10 bad case is about $42.
  - The stock closed as low as about $52 in September. These bad cases are
    values, not limits on the price.

---

## Footnotes and boxes

**How we got to our value.**
- PayPal's free cash flow after stock pay over the four quarters to
  2026-09-30 was about $5.3 billion. We add back about $1.3 billion of cash
  tied up in the buy-now-pay-later loans PayPal makes to sell, since it gets
  that money back when it sells them. That gives about $6.6 billion.
- PayPal's earnings carry costs that this cash flow does not show in that
  year, and we charge them:
  - losses on its loans, $0.67 billion before tax, which the cash-flow
    statement shows under investing, or inside the loan cash we add back
    above;
  - Singapore's new minimum tax, $0.37 billion for 2025, booked since then
    but first due in July 2027;
  - $0.12 billion of stock pay put into software.
- We also leave out $0.49 billion of working capital that came in during
  the year. It came in each of the last three years, but it is not earnings,
  so we don't count on it.
- That leaves about $5.0 billion, close to PayPal's own adjusted net income
  of $4.85 billion.
- We grow it 1.1% a year for five years, rising to 3%: the common path, set
  from history.
- We discount it at about 8.8% a year.
- We subtract debt, add cash and investments, net the customers' money
  against what PayPal owes them, and divide by about 831 million shares.
  More in our [process post](/blog/analyst-judgment-at-scale-december-2026).

**The recheck.** We checked the starting year against the filings and
against PayPal's earnings, and found the charges above. Our [process
post](/blog/analyst-judgment-at-scale-december-2026) says a question about
our own definition is shown, not charged. Losses on loans were such a
question, because our measure of cash flow never saw them; we now charge
lenders' credit losses for every name. The other three charges (stock pay
put into software, Singapore's minimum tax and the working-capital inflow)
are our own judgment for PayPal.

**The falling fee rate.** PayPal's average fee per dollar processed
fell from 1.68% to 1.58% over the past year and a half. Part of that is mix,
because thin-margin processing grows faster; part is incentives for large
merchants. PayPal doesn't size the split, and profit dollars are still up
1-2%.

**Not in our value.** None of these would move PayPal below our bar: the
value would have to fall about $16 a share before it was less than 30%
above the price.

| Item | Effect a share |
|---|---|
| Tax refunds that may have lowered the year's cash taxes, up to $0.25 billion (not sized in the filings) | Up to about −$5 |
| Shares bought back after 2026-09-30 | Under −$1 |
| The working-capital inflow, if it keeps coming | About +$9 |

Taken together, the two charges would leave the value about $88, still
above our bar.

---

*A note on process: this post was written in collaboration with an AI
assistant. That should surprise no one — an automated analyst pipeline is
what this site is. The valuation model, the numbers, and the sensitivity runs
come from that pipeline; the assistant also helped assemble the fact base,
check claims against the filings, research the Stripe-Advent bid, compare
PayPal with its peers, write a critique of the thesis from a value
investor's point of view, and draft passages of this post. The thesis, the
judgment calls, and the final words are mine. It ships under my name because
the responsibility is mine — including any errors.*
