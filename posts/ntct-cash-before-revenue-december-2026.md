---
title: "NetScout: The Cash Came Before the Revenue"
slug: ntct-cash-before-revenue-december-2026
date: 2026-12-07
summary: "NetScout cleared our screen with our value about 35% above its price. Measured by what the business earns, rather than cash that arrived ahead of the revenue, it is worth about $38 a share, about its price of $37 (Dec. 4, 2026). We passed. Here is what our review caught, and how."
author: Bobak Farzin
tags: [NTCT, dcf-fcff, process]
hero_ticker: NTCT
portfolio_update: false

agent_context:
  "@context": "https://explainvalue.ai/schema/v1/agent-context"
  "@type": "InvestmentThesisPost"
  ticker: "NTCT"
  company_name: "NetScout Systems, Inc."
  method: "dcf-fcff"
  asof_date: "2026-11-30"
  publication_date: "2026-12-07"
  decision: "pass"
  fair_value_usd_per_share: 45.57
  fair_value_note: "The screen's value after the recheck. On what the business earns, without the starting year's working-capital build, the same model gives 38.40."
  reference_market_usd_per_share: 36.80
  reference_market_source: "FMP close 2026-12-04"
  buy_below_usd_per_share: null
  shares_outstanding_billion: 0.071068
  net_debt_usd_billion: -0.5713
  valuation_inputs:
    base_cash_flow_usd_billion: 0.164
    base_window: "Four quarters to 2026-09-30: free cash flow less stock pay ($177.6M), less interest earned on NetScout's own cash ($10.9M), because the cash itself is counted, less a trade show that fell outside the window ($2.5M), charged in the recheck."
    owner_earnings_base_usd_billion: 0.133
    owner_earnings_note: "The base less the window's $31.4M working-capital build outside lease payments: customer prepayments +$27.6M, accrued pay +$12.9M, inventories -$15.9M, other items +$6.8M (FY2026 10-K and the 10-Qs to 2025-09-30 and 2026-09-30)."
    growth_path: "1.1% a year for five years, rising to 3.0% by year 15, then 3.0%: one common path set from historical outcomes."
    discount_rate: 0.0853
  review_findings:
    - "The base included a $31.4M working-capital build. Customer prepayments due beyond a year rose from $86.6M (FY2017) to $168.3M (FY2026) while revenue fell from $1,162M to $859M."
    - "The first half of FY2027's operating-profit gain came from Q1 ($14.5M against a $6.6M loss a year earlier). In Q2 revenue rose 1.4%, with $2.4M more software capitalized and a user conference moved to Q3."
    - "The CEO credited the half's Service Assurance growth to 'the timing of strong federal government-related orders'; product backlog fell from $50.8M (March) to $20.9M (September)."
    - "NIST: TLS 1.3's forward secrecy conflicts with the passive decryption used for visibility; NetScout's platform is built on deep packet inspection."
  what_would_change_the_decision:
    - "Earnings before working-capital timing grow toward the $164M base without further help from prepayments; next full read, the FY2027 10-K, due by about 2027-06-01."
    - "A price near $29.50 (the value on what it earns, $38.40, / 1.3). The encryption and prepayment questions would remain."
  source_artifacts:
    - kind: "recheck"
      path: "claude_workers/worker4/pass2/rechecks/recheck_NTCT_2026-11-30.priced.json"
      description: "The trade-show charge: $46.15 to $45.57."
    - kind: "replay"
      path: "claude_workers/worker6/ntct_post_2026-12-04/ntct_values_on_base.py"
      description: "Replays the run's path (ties to $46.15, $45.57 and the reverse run's -4.55%); gives the value on $132.8M."
    - kind: "review"
      path: "docs/explainvalue_biz/floor_rule_posts/NTCT/NTCT_value_investor_review_2026-12-06.md"
      description: "The independent value-investor review."
    - kind: "research_log"
      path: "docs/explainvalue_biz/floor_rule_posts/NTCT/NTCT_research_log.md"
      description: "Filing quotes, arithmetic, and the check of the review's citations."
  position:
    portfolio_weight_pct: 0
    entry_convention: "None: a pass. No buy-below price is set."
    benchmark: "SPY (residual)"
---

<div class="stat-row">
  <div class="stat">
    <div class="label">Our first value</div>
    <div class="value">About $46</div>
    <div class="sub">a share, from our screen</div>
  </div>
  <div class="stat">
    <div class="label">Value on what it earns</div>
    <div class="value">About $38</div>
    <div class="sub">without cash that came in early</div>
  </div>
  <div class="stat">
    <div class="label">Price</div>
    <div class="value">About $37</div>
    <div class="sub">close, Dec. 4, 2026</div>
  </div>
</div>

NetScout sells software and equipment that watch over large networks and
protect them from attack, for telecom carriers, large companies and
government agencies. It passed our initial
[screen](/blog/analyst-judgment-at-scale-december-2026) with a value about
35% above the price at the time. It has $571 million of cash and no debt,
its customers sign support contracts that renew, and the price seemed to ask
for cash flow that would shrink over time. Preparing a post for a position,
we dug in to learn more.

As we looked at the business and the financials, a few things jumped out
that gave us pause. Part of the cash flow came from timing: customers paying
further ahead each year for their contracts. Prepayments due more than a
year out roughly doubled in nine years, while revenue fell by about a
quarter. In effect, these customers are funding the business by paying in
advance, and that extra cash looked like earnings in the number we started
from.

This is our process at work: a human review gate changed our conclusion. We
broke the work into parts and had separate AI agents check each one. One
rechecked the year we started from against the filings. One took the cash
flow apart, line by line. A third, playing a skeptical value investor,
critiqued the whole case without being told what worried us. In total, we
found that about $31 million of the $164 million we started from was timing,
most of it customers paying ahead. Measured by what the business earns,
about $133 million a year, NetScout is worth about $38 a share, close to its
price, not $46.

So we passed.

> **On pricing.** Prices are the 2026-12-04 close ($36.80). We are not
> buying NetScout.

## What NetScout does

About two-thirds of NetScout's revenue is network monitoring and one-third
cybersecurity, including the Arbor line that protects networks from floods
of junk traffic (DDoS attacks). It names a long list of competitors:
- Cisco, Datadog and Dynatrace in watching company networks;
- Ericsson, Nokia and Viavi among carriers;
- Akamai, Cloudflare, F5 and Radware in protection from attacks.

## The cash came before the revenue

Measured from the cash in the four quarters to
September 2026, NetScout brought in about $164 million. Measured from the income
statement, the business earned about $133 million. The $31 million
difference is timing (lease payments, a real and recurring cost, are not
part of it):
- customers paying ahead: about $28 million;
- pay owed to staff but not yet paid: about $13 million;
- less parts bought ahead of need: about −$16 million;
- and smaller items.

This is a long shift, not one quarter. Revenue was $1.16 billion in fiscal
2017 and $0.86 billion in fiscal 2026. Over the same years, prepayments due
more than a year out went from $87 million to $168 million.

The same shift sits behind the $571 million of cash. Customers'
prepayments, $461 million in September, are about four-fifths of it. The
cash is NetScout's, but much of the pile would not be there if customers
paid on delivery.

Flat revenue cannot keep producing that cash forever. Without it, NetScout
earns about $133 million a year for its owners, which gets us to about $38
a share. At about $37, the price asks for cash flow to grow about 0.4% a
year for five years, against the 1.1% of our common path. So on what it
earns, NetScout is about fairly priced.

The case against us: the shift has run for nine years. If customers keep
paying further ahead, the cash keeps coming, and our first value was
right. We passed because we are uncertain how this plays out going
forward.

## What else the review found

- **The jump in profit was mostly one quarter.** Operating profit roughly
  doubled in the first half, but most of the gain was one quarter, set
  against a loss a year earlier. In the second quarter revenue rose 1.4%,
  and two one-offs cover most of the gain: software counted as an asset,
  and a conference moved.
- **Much of the half's growth was federal timing.** NetScout's chief executive
  credited the first half's growth in its network-monitoring business to
  "the timing of strong federal government-related orders." Its backlog of
  product orders fell from $50.8 million in March to $20.9 million in
  September.
- **Encryption works against the core technology.** NetScout watches
  networks by reading the traffic itself ("deep packet inspection"). NIST,
  the U.S. standards agency, notes that the forward secrecy built into
  modern encryption (TLS 1.3) "conflicts with the passive decryption
  techniques used today for visibility."
- **The 2015 deal.** In 2015 NetScout issued 62.5 million shares, at
  $36.89 each, to buy Danaher's communications business. The stock is back
  at about that price.

## How the review worked

Several AI agents worked on NetScout, each on one part, and a person
decided.

- **Independence by design.** The reviewer got the call, the files and our
  notes, not the author's concern. Our notes already showed the timing; we
  read it softly, and it read it hard and put a number on it.
- **Checking the checker.** We checked nine of its citations against the
  sources; all held.
- **It corrected us too.** We had written that operating profit doubled;
  most of that was one quarter, set against a loss. Our figures for cash
  before timing had left out lease payments.

Agents can collect and synthesize the data at scale, and they can critique
and refine it. They can apply judgment in some ways, but in the end this is
a human decision based on the collected information. This matches the
portfolio manager's role at a fund: any number of analysts can make a
pitch or bring the information, but the decision ends with a person
pulling it together. Here the person did two more things: noticed that
something was off before the review came back, and asked for a skeptic to
argue the other side.

## What would change our mind

- **The business earns its way there.** If NetScout's earnings, before
  timing, grow toward the $164 million we started from without more help
  from prepayments, we would look again. The next full read is the annual
  report for the year to March 2027, due by about June 1, 2027.
- **A much lower price.** About $29.50 would put our $38 value 30% above
  the price. Even then, two questions would remain: encryption, and how
  long customers keep paying further ahead.

---

## Footnotes and boxes

**How we got to our first value.**
- NetScout's free cash flow after stock pay over the four quarters to
  2026-09-30 was about $178 million.
- We take out about $11 million of interest earned on its cash, because
  we count the cash itself below.
- We take out about $2.5 million for an annual trade show that fell
  outside the year.
- That leaves about $164 million.
- We grow it 1.1% a year for five years, rising to 3% by year 15; the
  common path is set from history.
- We discount it at about 8.5% a year.
- We add about $571 million of cash and securities and divide by about 71
  million shares. NetScout has no debt.

More in our [process post](/blog/analyst-judgment-at-scale-december-2026).

**The value on what it earns.** The same steps on about $133 million,
which is $164 million less the $31 million of timing, give about $38.

---

*A note on process: this post was written in collaboration with an AI
assistant. That should surprise no one — an automated analyst pipeline is
what this site is. The valuation model and the numbers come from that
pipeline; the assistant also helped assemble the fact base, check claims
against the filings and a value investor's critique, and draft passages
of this post. The decision to pass, the judgment calls and the final words
are mine. It ships under my name because the
responsibility is mine — including any errors.*
