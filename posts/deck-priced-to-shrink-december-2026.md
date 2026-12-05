---
title: "Deckers: Two Growing Brands, Priced to Shrink"
slug: deck-priced-to-shrink-december-2026
date: 2026-12-04
summary: "At about $81 (Dec. 3, 2026), Deckers is priced for its cash flow to shrink about 3% a year for five years, worse than any five years since fiscal 2016. We value it at about $108, about 33% above the price, and are opening a small position."
author: Bobak Farzin
tags: [DECK, dcf-fcff, Footwear]
hero_ticker: DECK
portfolio_update: true

# ── Agent-readable context (rendered as JSON-LD; invisible to humans) ──
agent_context:
  "@context": "https://explainvalue.ai/schema/v1/agent-context"
  "@type": "InvestmentThesisPost"
  ticker: "DECK"
  company_name: "Deckers Outdoor Corporation"
  method: "dcf-fcff"
  asof_date: "2026-11-30"
  publication_date: "2026-12-04"

  fair_value_usd_per_share: 107.77
  reference_market_usd_per_share: 80.98
  reference_market_source: "FMP close 2026-12-03"
  buy_below_usd_per_share: 82.90
  shares_outstanding_billion: 0.13348
  net_debt_usd_billion: -1.1885

  valuation_inputs:
    base_cash_flow_usd_billion: 0.912
    base_window: "Four quarters to 2026-09-30: free cash flow less stock pay ($1,006.6M), less interest earned on Deckers' own cash ($45.8M), because the cash itself is counted; less IEEPA tariff net refunds ($46.0M) and the interest on them ($3.0M), one-offs charged in the recheck. The buyback excise tax owed ($6.2M) is taken from cash."
    growth_path: "1.1% a year for five years, rising to 2.5% by year 15, then 2.5%: one common path set from historical outcomes."
    discount_rate: 0.0893

  bad_cases:
    one_in_four_usd_per_share: 83.06
    one_in_ten_usd_per_share: 55.02
    definition: "Levels that the next five years' average cash flow stayed above in 3 of 4 and 9 of 10 training cases, for companies with histories as steady as Deckers' (0.82 and 0.56 of the base). Base rates, not forecasts."

  price_implied:
    growth_first_five_years: -0.0336
    discount_rate_market_weights: 0.0893
    path: "Cash flow falls about 3% a year for five years, keeps shrinking more slowly to a low of about 78% of today's in year 10, and is about 94% of today's in year 20."

  cross_method_agreement:
    dcf_fcff: 107.77
    consensus_target_median: 96
    ev_ebitda_peer: 118.26
    pe_multiple_peer: 135.93
    notes: "Consensus is the cached median of 21 analysts as of 2026-11-28. The peer checks rest on three peers (On, Crocs, Birkenstock) and on trailing earnings that include the tariff refunds; they are before the recheck."

  alternative_views_worth_raising:
    - anchor: "This year's guidance: one year about 3% lower, then the common path"
      delta_per_share_usd: -4.04
      detail: "About $103.73. The October guidance, without the tariff refunds, implies operating profit about 3% below last year's."
    - anchor: "Cash flow stays flat for five years, then the common path"
      delta_per_share_usd: -7.64
      detail: "About $100.13, about 24% above the price: below the +30% bar."
    - anchor: "Discount rate 0.5 points higher (9.43%)"
      delta_per_share_usd: -6.97
      detail: "About $100.80. At 8.43%, about $115.91."
    - anchor: "Cash flow never grows again"
      delta_per_share_usd: -22.36
      detail: "About $85.41, about 5% above the price."
    - anchor: "Count the tariff refunds that arrived after the base window"
      delta_per_share_usd: 0.25
      detail: "$41.9M of net refunds and $1.7M of interest arrived Oct 1-8, after the 9/30 cut-off; after tax at about 22.7%. Further claims are pending."
    - anchor: "Operating margin at its 17-year median (17.9%)"
      delta_per_share_usd: -21.3
      detail: "About $86.5, scaling enterprise value by 17.9/22.8 (the window's margin without refunds); about $91 on the 21.5% guide."

  key_uncertainties:
    - "Both brands slowing: HOKA +6.8% and UGG +3.5% in Q2 FY2027; the October guidance cut sales to $5.700-5.725B."
    - "Operating margin about 21.5% this year without tariff refunds, against 23.1% in FY2026."
    - "The holiday quarter (UGG's largest) after weak Black Friday store traffic."
    - "Tariffs: duties continue; refunds of earlier duties are pending; two consumer class actions with no accrual."
    - "A consumer downturn would weigh on every consumer-goods company."
    - "UGG's last fashion cycle: operating profit over the five years after 2011 averaged about 55% of 2011's (about 63% without a one-off write-down); the margin fell from 20.7% to 8.6% by FY2016."
    - "The operating margin is near the top of its 17-year range (median 17.9%)."
    - "Q2 FY2027 growth came from shipments into retailers: receivables +25.3% on wholesale sales +5.5%, while UGG's direct sales fell 8.4%."

  falsifiers:
    - "FY2027 (10-K, expected about 2027-05-21): operating cash flow less purchases of property and equipment, stock-based compensation, interest income and IEEPA net refunds at or above $899.9M (the base window on the same basis). With the first half reported, equivalently October 2026-March 2027 at or above $1,044M."

  source_artifacts:
    - kind: "cached_valuation"
      path: "/srv/shared-cache/valuations/DECK/dcf-fcff.json"
      description: "dcf-fcff, cached 2026-11-28: $113.13 before the recheck."
    - kind: "recheck"
      path: "claude_workers/worker4/pass2/rechecks/recheck_DECK_2026-11-30.priced.json"
      description: "Tariff refunds, refund interest and buyback excise tax charged: $107.77."
    - kind: "replay"
      path: "claude_workers/worker7/deck_post_2026-12-03/deck_values_on_base.py"
      description: "Replays the run's shape (reproduces $113.13 and $107.77); gives the price-implied path and the table of paths."
    - kind: "research_log"
      path: "docs/explainvalue_biz/floor_rule_posts/DECK/DECK_research_log.md"
      description: "The filing quotes and arithmetic behind the post."
    - kind: "research_note"
      path: "docs/explainvalue_biz/floor_rule_posts/DECK/DECK_unsized_items_filings_2026-12-03.md"
      description: "The four items the recheck left unsized, from the 10-Q and 10-K."
    - kind: "research_note"
      path: "docs/explainvalue_biz/floor_rule_posts/DECK/DECK_fy2022_cash_flow_2026-12-03.md"
      description: "Why FY2022 cash flow fell: the inventory build, from the 10-Ks."

  agent_guidance_for_readers:
    - "At the Q3 FY2027 print (late January 2027), check HOKA and UGG growth against the October guidance, and the operating margin without refunds against about 21.5%. The position size (2%) is revisited then."
    - "At the FY2027 10-K (about 2027-05-21), test October 2026-March 2027 cash flow on the falsifier's basis against $1,044M."
    - "We act at prices below about $83, where our value is at least 30% above the price. Ask whether news since publication changes the value."

  position:
    portfolio_weight_pct: 2.0
    entry_convention: "T+1 close, at prices below about $83 (value / 1.3)"
    benchmark: "SPY (residual)"
---

<div class="stat-row">
  <div class="stat">
    <div class="label">Our value</div>
    <div class="value">About $108</div>
    <div class="sub">a share</div>
  </div>
  <div class="stat">
    <div class="label">Price</div>
    <div class="value">About $81</div>
    <div class="sub">close, Dec. 3, 2026</div>
  </div>
  <div class="stat">
    <div class="label">What the price asks</div>
    <div class="value">About −3% a year</div>
    <div class="sub">for five years, worse than any five since fiscal 2016</div>
  </div>
</div>

Deckers is priced as if the business will shrink faster than in any five-year period since fiscal 2016.
At about $81 the price requires its cash flow, after stock pay, to fall about 3% a year
for five years before it grows again. Yet in every five-year period since
fiscal 2016, its cash flow averaged more than at the start of the five years: at worst, about 17% more. The last time we have seen a period as bad as implied was during UGG's fashion cycle after 2011.

We value Deckers at about $108 a share, about 33% above the price. If its
cash flow never grows again, it is worth about $85, still above the price.
The company has no debt, high margins for a shoe company, and a price that
asks for far less than it has delivered.

## How we found it

Deckers came out of our [screen](/blog/analyst-judgment-at-scale-december-2026), where we value every company on its own cash flow, grown along one common path
set from history. We maintain the 30% bar there as our filter for a candidate name for review, which led to this post. Any process will have errors, and the 30% bar is our margin for all the things we could have missed. Deckers clears our margin of safety at about $83 or below.

We noticed that on November 30 the price fell 4% with about six times its usual volume. Two
things happened that day. MSCI dropped Deckers from its main US index, so
funds that track the index had to sell. And footwear stocks fell on
reports of weak Black Friday store traffic. Neither is news about Deckers
itself, but store traffic matters to UGG, whose biggest quarter runs from
October to December. None of this changes our assessment of the value of the company.

> **On pricing.** Prices are the 2026-12-03 close ($80.98), the snapshot
> we analyzed. We trade at the close on the day after we publish, at any
> price below about $83. Deckers' next results are expected in late
> January 2027; the date isn't announced yet.

## The cross-checks

| Method | Value a share | |
|---|---|---|
| Our model | About $108 | |
| Peers' price to earnings (On, Crocs, Birkenstock) | About $136 | |
| Peers' enterprise value to EBITDA (On, Crocs, Birkenstock) | About $118 | |
| Analysts' median target (21 analysts) | About $96 | Range about $70 to $137 |
| Price, 2026-12-03 close | About $81 | |

The methods don't agree on a number, but they all put the value above the
price. The two peer checks rest on only three peers, and on trailing
earnings that include the one-off tariff refunds, which flatters them a
little. We don't lean on the analysts, but their targets give a disciplined outside view of how far we sit from the consensus.

## What Deckers sells

Deckers is two brands. HOKA makes running shoes; UGG makes sheepskin boots
and casual shoes. Together they were 97% of sales last fiscal year, about
half each. Contract factories, mainly in Vietnam and Indonesia, make them.

Deckers makes 59% of its sales, in dollars, through retailers and the other 41%
directly to consumers, online and in its own stores. It says selling direct lifts its
gross margin, so the mix between the two moves its margin up or down. It does not
disclose the margin on each selling route. 

It is very profitable for a shoe company. Its operating margin was 23.1%
last fiscal year, near the top of its peers. This year it expects about
23%, or about 21.5% leaving out one-off tariff refunds.

| Company (fiscal year end) | Operating margin |
|---|---|
| Birkenstock (Sep 2025) | 26% |
| **Deckers (Mar 2026)** | **23%** |
| Crocs (Dec 2025) | 22%, adjusted |
| Lululemon (Feb 2026) | 20% |
| On (Dec 2025) | 13% |
| Nike (May 2026) | 8% |

## What the price asks

After stock pay, Deckers' free cash flow grew from about $48 million in
fiscal 2016 to about $1.05 billion in fiscal 2026, and it was positive in
every one of those years.

The current price implies that our starting cash flow, about $0.91
billion, falls about 3% a year for the next five years and continues shrinking to about 78% of today's level in year 10. Only after year 10 does it grow again.

Many different futures would fit this price. To compare companies on the
same footing, we describe each one with a single shape: a growth rate for
five years, then a steady return to long-run growth. The −3% is the rate
that shape needs to match the price.

Our record, which starts in fiscal 2016, has nothing like it. In every
five-year stretch since then, cash flow averaged more than in the year the
stretch began. The worst, the five years after fiscal 2018, still averaged
about 17% more. That stretch includes the worst year in our record, fiscal
2022, when Deckers built inventory through the supply-chain crunch:
inventory rose 82% while sales rose 24%, and cash flow fell to about $95
million. It recovered once the build stopped.

Before 2016, Deckers had a stretch like the one the price asks for.
After a peak in 2011, UGG went through a fashion cycle. A warm winter left
retailers with boots they had not sold, shoppers began to buy "when they
plan to actually wear the shoes", and sheepskin cost about 40% more in
2012 (all from Deckers' annual report for 2013). Over the next five years,
operating profit averaged about 55% of 2011's, or about 63% leaving out a
one-off write-down, and the margin fell from about 21% to under 9% by
fiscal 2016. That is about our 1-in-10 bad case. Deckers' latest quarterly
report uses similar words: consumers are "delaying purchasing until closer
to the time of immediate need."

Two other ways to read the price:

**Against history.** Across our research, one steady company in four saw
its next five years' cash flow average less than about 82% of where it
started, and one in ten less than about 56%. For Deckers, those bad cases
are worth about $83 and about $55, and today's price sits just below the
first. They are base rates across many companies, not forecasts for
Deckers, but they say the price already assumes worse than a 1-in-4
outcome.

**On cautious numbers.** Our starting point already takes out the one-off
tariff refunds. What different paths would be worth:

| If cash flow over the next five years... | Value a share |
|---|---|
| ...grows along our common path | About $108 |
| ...stays flat, then grows slowly | About $100 |
| ...never grows again | About $85 |
| ...falls about 3% a year, as the price asks | About $83, about the price |

If cash flow stays flat for five years, the value is above the price, but
by less than our bar. If it never grows again, the value is still a little
above the price.

## Why the market might be asking it

The market has its reasons and they seem to stem from both brands slowing sales growth. HOKA grew 15.9% last
fiscal year, then 7.7% and 6.8% in the first two quarters of this one. UGG
grew 8.2%, then 4.9% and 3.5%. In October, Deckers cut this year's sales
guidance to about $5.7 billion, up about 4%, and lowered its outlook for
both brands. Direct sales fell last quarter, 6.4% on a comparable basis.
Tariffs raise its costs. And Black Friday store traffic was weak, in the
middle of UGG's biggest quarter.

Its margin is also near the top of its range. Over 17 years it ran from
about zero to about 25%, with a median of about 18%. At that median, our
value would be about $87 to $91.

This year's guidance, without the tariff refunds, implies operating profit
about 3% lower than last year's. That is one year of what the price asks
for five.

That is a slowdown, not a decline. Both brands still grow, sales are still
guided up, and the margin is still near the top of its peers. One year
like this one, then back on our path, would put our value at about $104,
still about 28% above the price. The price asks for this year five times
over.

## What you have to believe

The core belief: sales and margins hold up in the near term, or at least
fall more slowly over the next few years than the price implies.

| Belief | Where it stands | Fine if | A problem if | When we'll know |
|---|---|---|---|---|
| HOKA keeps growing | +6.8% last quarter; guided to high single digits for the year | Growth stays positive | Sales fall year on year for two quarters | Each quarter; next in late January |
| UGG holds through the holidays | +3.5% last quarter; guided to low single digits; weak Black Friday store traffic | Holiday-quarter sales about level with last year's | A clear fall in the holiday quarter | Late January 2027 |
| The margin holds | About 21.5% this year without refunds, against 23.1% last year | About 20% or better | Below 20% for a full year | Each quarter |
| Tariffs stay manageable | Duties continue; refunds of earlier duties still coming | The margin guidance holds | New duties push the margin guidance down | Each quarter |
| Retailers sell what they bought | Last quarter, receivables +25% on wholesale sales +5.5%; UGG's own direct sales −8.4% | Receivables back in line with sales | Receivables keep outrunning sales while direct sales fall | Late January 2027 |

The holiday quarter can define the near term, but it may take many
quarters before we know for sure. A downturn that squeezes consumers may
matter more than anything specific to Deckers, but it would hit every
company that sells to consumers.

**The upside we don't pay for.**
- Buybacks below our value: Deckers bought back $637 million of its stock
  in the first half of this fiscal year, at about $99 a share, and its
  guidance assumes $1.0 billion for the year. Our value holds the share
  count fixed.
- Tariff refunds: about $42 million more arrived in early October, after
  our cut-off, and further claims are pending. Our value counts none of
  it.

## What would make us wrong

One test, and the dates.
- **The test.** Deckers' cash flow for fiscal 2027, the year to March
  2027, must come in at or above about $900 million on our basis:
  operating cash flow, less capital spending, stock pay, interest income
  and the tariff refunds. That is its level in the year we started from.
  Below it, our starting point is too high.
- **Where it stands.** The first half is already in, so the test comes
  down to the second. October to March must bring in at least as much as
  the same half a year earlier, about $1.04 billion.
- **It is a real test.** The guidance implies operating profit about 3%
  lower this year without the refunds.
- **When.** Deckers reports the holiday quarter in late January and has
  filed its annual report in late May in each of the last two years.

| Date | What | What we watch |
|---|---|---|
| Late Jan 2027 (not yet announced) | Results for October to December, UGG's biggest quarter | HOKA and UGG growth against guidance; the margin without refunds |
| About May 21, 2027 | Fiscal 2027 results and the annual report | The test: October-March cash flow against about $1.04 billion |

## Position

We are starting with a 2% position. Deckers reports its holiday quarter
in late January, and we will revisit the size then, up or down. Three
things shape it:

- **The stock moves more than the market.** Over three years of weekly
  returns, its beta to the S&P 500 is about 1.3 (1.0 over five). Its
  swings, about 44% a year, are about three times the S&P 500's, and most
  of that is its own risk, not the market's.
- **The business is sound.** Cash flow after stock pay grew about
  twentyfold in ten years. Deckers has no debt and about $1.2 billion of
  cash.
- **Much of the downside is already in the price.** The price sits just
  below the 1-in-4 bad case, about $83. The 1-in-10 bad case is about $55.
  These bad cases are values, not limits on the price.

---

## Footnotes and boxes

**How we got to our value.**
- Deckers' free cash flow after stock pay over the four quarters to
  2026-09-30 was about $1.01 billion.
- We take out about $0.05 billion of interest earned on its cash, because
  we count the cash itself below.
- We take out about $0.05 billion of one-off tariff refunds and the
  interest on them (the recheck, below).
- That leaves about $0.91 billion.
- We grow it 1.1% a year for five years, rising to 2.5%: the common path,
  set from history.
- We discount it at about 8.9% a year.
- We add about $1.19 billion of cash, net of early-October buybacks and
  the tax owed on buybacks, and divide by about 133 million shares.
  Deckers has no debt.
  More in our [process post](/blog/analyst-judgment-at-scale-december-2026).

**The recheck.** We checked the starting year against the filings. It
included about $46 million of refunds of tariffs Deckers had paid in
earlier years, and $3 million of interest on them. They will not recur, so
we took them out. We also took out about $6 million of tax Deckers owes on
shares it bought back. Together, these moved our value from about $113 to
about $108.

**Not in our value.** The filings mention four items they do not size:
- money Deckers owes its factories out of the refunds;
- tax on the refunds;
- a one-off tax saving from the 2025 tax law;
- a switch of warehouse operator in Europe.

They point both ways. Where the filings allow a bound, it is about $2 a
share or less.

---

*A note on process: this post was written in collaboration with an AI
assistant. That should surprise no one — an automated analyst pipeline is
what this site is. The valuation model, the numbers, and the sensitivity
runs come from that pipeline; the assistant also helped assemble the fact
base, check claims against the filings, size the items our recheck left
open, and draft passages of this post. The thesis, the judgment calls, and
the final words are mine. It ships under my name because the
responsibility is mine — including any errors.*
