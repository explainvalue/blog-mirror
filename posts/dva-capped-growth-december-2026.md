---
title: "DaVita: A Strong Operator With Capped Growth"
slug: dva-capped-growth-december-2026
date: 2026-12-07
summary: "At about $166 (Dec. 4, 2026), DaVita trades about where we value it, about $160. The government sets or anchors most of its prices, so it has few ways to grow. Our buy-below price is about $123."
author: Bobak Farzin
tags: [DVA, dcf-fcff, Health Care Services]
hero_ticker: DVA
portfolio_update: false

agent_context:
  "@context": "https://explainvalue.ai/schema/v1/agent-context"
  "@type": "InvestmentThesisPost"
  ticker: "DVA"
  company_name: "DaVita Inc."
  method: "dcf-fcff"
  asof_date: "2026-11-30"
  publication_date: "2026-12-07"
  fair_value_usd_per_share: 160.46
  reference_market_usd_per_share: 165.51
  reference_market_source: "FMP close 2026-12-04"
  buy_below_usd_per_share: 123.43
  shares_outstanding_billion: 0.0629
  valuation_inputs:
    base_cash_flow_usd_billion: 1.112
    base_window: "Four quarters to 2026-09-30: free cash flow less stock pay ($1,193.0M), less a one-time tax refund ($80.9M) charged in the recheck."
    growth_path: "1.1% a year for five years, rising to 2.0% by year 15, then 2.0%. The long-run rate is the owner's call for a business whose main price the government sets; the method's sector rate is 3.0%."
    discount_rate: 0.0823
  bad_cases:
    one_in_four_usd_per_share: 69.24
    one_in_ten_usd_per_share: 0.00
    definition: "Levels that the next five years' average cash flow stayed above in 3 of 4 and 9 of 10 training cases, for companies with histories as steady as DaVita's (0.82 and 0.56 of the base). Base rates, not forecasts. In the 1-in-10 case the debt exceeds the business's value."
  price_implied:
    growth_first_five_years: 0.006
    discount_rate_market_weights: 0.0789
  cross_method_agreement:
    dcf_fcff: 160.46
    consensus_target_median: 220
    notes: "Nine analysts as of 2026-11-28, range $140-287; two targets date from 2025."
  key_uncertainties:
    - "Nearly all profit comes from the 11% of patients with private insurance."
    - "Private revenue grew 0.6% in 2025 and 1.2% in the first nine months of 2026, against 4-6% for Medicare."
    - "HHS's October 2026 plan names the two largest dialysis companies' pricing as a problem."
    - "Funded debt of $10.8B; $8.3B matures in 2030-31."
  alternative_views_worth_raising:
    - anchor: "Long-run growth 2.5% instead of 2.0% (patient growth partly returns)"
      delta_per_share_usd: 17.24
      detail: "About $177.70; the method's sector rate, 3.0%, gives $198.20."
    - anchor: "The starting year's deferred-tax add-back ($108.8M) does not recur"
      delta_per_share_usd: -24.02
      detail: "About $136.44 at 2.0% long-run growth."
    - anchor: "Discount rate re-solved at the lower value"
      delta_per_share_usd: null
      detail: "Our convention holds the run's 8.23%. Re-solving the self-consistent rate at the lower equity value would lower it and raise the value; not priced."
  falsifiers:
    - "FY2026 (10-K, due by 2027-03-01): operating cash flow less capital spending less stock pay at or above $1,091M; with nine months in, Q4 2026 at or above $276M."
  source_artifacts:
    - kind: "priced_call"
      path: "claude_workers/worker7/dva_post_2026-12-06/pricing/dva_long_run_rate_priced_2026-12-06.json"
      description: "The owner's 2.0% long-run growth, priced with the run's own compute: $160.46."
    - kind: "recheck"
      path: "claude_workers/worker4/pass2/rechecks/recheck_DVA_2026-11-30.priced.json"
      description: "The one-time tax refund charged: $218.12 to $198.20."
    - kind: "research_log"
      path: "docs/explainvalue_biz/floor_rule_posts/DVA/DVA_research_log.md"
      description: "The filing, call and outside-source quotes behind the post."
  position:
    portfolio_weight_pct: 0
    entry_convention: "A close at or below $123.43 (value / 1.3) triggers a review; a position is considered then, its size set that day."
    benchmark: "SPY (residual)"
---

<div class="stat-row">
  <div class="stat">
    <div class="label">Our value</div>
    <div class="value">About $160</div>
    <div class="sub">a share</div>
  </div>
  <div class="stat">
    <div class="label">Price</div>
    <div class="value">About $166</div>
    <div class="sub">close, Dec. 4, 2026</div>
  </div>
  <div class="stat">
    <div class="label">Our buy-below price</div>
    <div class="value">About $123</div>
    <div class="sub">our value is 30% above this</div>
  </div>
</div>


DaVita provides dialysis to about 200,000 Americans whose kidneys have
failed. It is a critical service, provided three times a week for life or
until the patient receives a transplant. Two companies run about
three-quarters of the country's dialysis centers, and at DaVita,
government programs pay for about nine patients in ten. Medicare sets or
anchors the price for most of this care, which in effect caps the profit
on those patients and defines the company's future growth path. Nearly all
of DaVita's profit comes from the one patient in ten with private
insurance. We value the company at about $160 a share, near the market
price. We would buy near $123 a share, where our value is 30% above the
price. This post explains the business, and how our value changed as we
learned it.

> **On pricing.** Prices are the 2026-12-04 close ($165.51). We are not
> buying today. We will consider a position at the first close at or below
> $123.43.

## How we got here, and what we changed

DaVita came out of our [screen](/blog/analyst-judgment-at-scale-december-2026)
with a first value of $218 a share, about 32% above the price. A gap
between our value and the price is not an automatic trade, so we did more
research. We learned about the business and the competitive landscape. By
its results, DaVita is the stronger of the two companies that dominate this
market, and it provides a critical service. But we also found two things
that brought our value down.

First, we changed our view of how fast DaVita can grow over the long run.
Our DCF projection assumes a company grows with the economy over time at
3% a year. But DaVita can't: Medicare sets or anchors most of its prices,
which have risen 1-2% a year, and its patient count is not growing.
We now assume 2%. That alone takes our value from $218 to about $178.

Second, our recheck of the filings found a one-time tax refund in the year
we started from, the four quarters to September 2026. About $81 million was
collected in the fourth quarter of 2025 on a tax receivable built up
earlier that year. We took it out, and the value fell to about $160: a
smaller change, but still about $18 a share.


## The economics of dialysis

**Who pays.** About 89% of DaVita's U.S. patients are on government
programs, mostly Medicare. Medicare has covered kidney failure at any age
since 1972. It pays one price per treatment, $281.71 in 2026, and raises it
each year by a formula: cost inflation less a productivity cut, about 2% in
recent years.

**Medicare pays about what the care costs.** Congress's advisers on
Medicare payment, MedPAC, put Medicare's margin at freestanding dialysis
centers between −1.1% and 8.4% each year from 2012 to 2024 (4.5% in 2024).
DaVita, counting its overhead, said in its annual reports from 2012 to 2018
that "we lose money on each Medicare treatment."

**Private insurers pay much more.** A privately insured patient's plan pays
first, for up to 33 months, at a price DaVita negotiates. By our
arithmetic on DaVita's 2025 figures, a privately insured patient brings in
about $139,000 a year, against about $45,000 from government programs, for
the same care. About 22,000 privately insured patients, at about $94,000
more each, come to about $2.1 billion: roughly the whole of DaVita's U.S.
dialysis operating profit ($2.08 billion). DaVita's own words: private payers "generate nearly all of
our profits."

**Two companies run about three-quarters of the centers.** DaVita and
Fresenius Medical Care had three-quarters of the facilities and of
traditional Medicare's treatments in 2024. So an insurer has few places to send its
members, and that is part of why private prices hold.

**Why take Medicare patients at all?** If Medicare pays about what the care
costs, why does DaVita treat Medicare patients? Because it can't have the
profitable patients without them. The privately insured patient becomes a
Medicare patient after 33 months, and keeps coming to the same clinic.
Medicare's rules don't let a clinic discharge a patient because the payer
changed. And, as DaVita puts it, "virtually all patients can qualify for
Medicare," so a clinic that turned them away would have few patients. What
DaVita does choose is where to build: it has said it opens centers where
there are enough privately insured patients to carry the rest. Its managers
call this a cross-subsidy: the one patient in ten with private insurance
makes up for the nine on government programs.

**Two refinements.** Medicare Advantage plans, private plans that cover
Medicare patients, now pay DaVita "a negotiated rate that is generally
higher than Medicare FFS rates," meaning traditional Medicare's. And the 33
months protects DaVita less than it did: in 2022 the Supreme Court let
employer plans limit dialysis coverage, as long as they treat everyone
alike.

## How predictable it is

**The private share has hardly moved.** It was 13% of DaVita's patients in
2008 and 10% by 2012. Since then it has stayed between 10% and 12% every
year. The first fall, from 2008 to 2012, came as government patients grew
faster. The second, in 2017, coincided with some insurers refusing charity
help with exchange premiums.

**The other company runs on the same arithmetic.** In 2011 Fresenius
wrote that Medicare and Medicaid pay "less than our average cost per
treatment," and that private payers "both subsidize the losses" and
"generate a substantial portion of the profits." Its private share is
"around 11%... quite sticky," the same as DaVita's.

**But a steady mix does not make a steady profit.** Over the ten years to
November, DaVita's stock rose about 190% and Fresenius's fell about 29%.
Fresenius's dialysis margin fell from about 18% in 2020 to about 8% in 2024
(the two figures use different segment definitions). Its own reasons:
labor costs, patient deaths in the pandemic, weak treatment growth and, in
its words, "our own clear operational miss" in winning referrals. DaVita
had a smaller version of the same kind of year in 2022, when labor costs
jumped and its operating income fell 25%. Its private share held at 10%
that year.

**Growth is the hard part.** DaVita's revenue is price times patients:
- Medicare's base price per treatment rose from $240.36 in 2013 to $281.71
  in 2026, about 1.2% a year. DaVita's chief executive says "roughly 1%" a year over the
  past decade.
- U.S. dialysis patients grew 1.8% a year from 2013 to 2023, but only 0.2%
  a year from 2018 to 2023. DaVita's own count has fallen about 0.5% a year
  since 2019.
- Private revenue grew 0.6% in 2025 and 1.2% in the first nine months of
  2026. The end of the enhanced exchange subsidies costs about $40 million
  this year, by the company's estimate.

Free cash flow after stock pay was about $1.24 billion in 2019 and $1.17
billion in 2025: flat in dollars. Per share it rose, because DaVita bought
back half its shares, partly with borrowed money.

**What could still lift it:** more patients, if the aging population and
diabetes bring back the growth of the years before 2018; Medicare
Advantage, which pays more and covers a growing share of patients; and cost
savings.

**What works against it:** drugs that slow kidney disease, the
government's push for more transplants, wages rising faster than a price
that grows 1-2% a year, and Washington's attention. In October, HHS
wrote that "two companies control roughly 74 percent of the market" and
that private insurers pay "up to 500 percent" more than traditional
Medicare, and said it would look into "anticompetitive payment and legal
strategies used by the largest firms."

## What we do

**Our value is about $160 a share, about 3% below the price.**

**What the price asks.** At about $166, the price asks DaVita's cash flow
to grow about 0.6% a year for five years, then rise to our 2%:
about what it delivered from 2020 to 2025 on the same measure (0.6% a
year). The market is not missing anything here.

| If cash flow over the next five years... | Value a share |
|---|---|
| ...grows as fast as the price asks | About $166, the price |
| ...grows along our common path | About $160 |
| ...stays flat, then grows slowly | About $135 |
| ...never grows again | About $91 |

**Against history.** Across our research, one steady company in four saw
its next five years' cash flow average less than about 82% of where it
started, and one in ten less than about 56%. For DaVita, those bad cases
are worth about $69 and $0. In the worse one, the debt is larger than what
the business would be worth. They are base rates across many companies,
not forecasts for DaVita.

**The cross-check.** Analysts are more hopeful than we are. Their median
target is $220, from nine analysts, with a range of $140 to $287. We
don't lean on them, but their targets are a useful outside view of how far
we sit from the consensus.

**The debt.** DaVita carries about $10.8 billion of debt, and $8.3 billion
of it comes due in 2030-31. Debt and the partners in its clinics come
ahead of shareholders, so small changes in the business move our value a
lot.

**Our rule.** We buy when our value is at least 30% above the price
([process post](/blog/analyst-judgment-at-scale-december-2026)). That is
about $123. We may never see it. However, we will keep DaVita on our watch
list and continue to review it. If the market gives us a very low price, we
may choose to act.

**Our test.** Whatever the price does, our value rests on DaVita's cash
flow holding up. Its operating cash flow for fiscal 2026, less capital
spending and stock pay, must come in at or above about $1.09 billion (the
annual report, due by March 1, 2027). Nine months are in, so the fourth
quarter needs about $276 million. Below that, our starting point is too
high.

**What would make us bullish:**
- **The private share** in the annual report: rising above its 10-12%
  range, for a reason that looks lasting.
- **Patients:** growth returning toward its pre-2018 pace would lift our
  value. At 2.5% long-run growth instead of 2%, our value would be about
  $178.
- **Government policy:** a change that lets government prices rise well
  above 2% a year. That would raise our long-run growth, and the value
  could move a lot.

## Position

None today. If a close reaches about $123, we will review the environment
and consider a position.

---

## Footnotes and boxes

**How we got to our value.**
- DaVita's free cash flow after stock pay over the four quarters to
  2026-09-30 was about $1.19 billion.
- We take out about $0.08 billion of one-time tax refund (the recheck,
  below). That leaves about $1.11 billion.
- We grow it 1.1% a year for five years, rising to 2.0% by year 15, then
  2.0%.
- We discount it at about 8.2% a year.
- We subtract about $10.8 billion of debt and the value of the partners'
  stakes in DaVita's clinics, add cash, and divide by about 63 million
  shares.

More in our [process post](/blog/analyst-judgment-at-scale-december-2026).

**Two discount rates.** Our value discounts at about 8.2% a year, the rate
our model solves for its own mix of debt and equity. "What the price asks"
uses the market's own mix, about 7.9%, as in our other posts. At our 8.2%,
the price asks for about 1.4% a year instead of 0.6%: still about our own
path, so the conclusion is the same.

**The recheck.** We checked the starting year against the filings. It
included about $81 million collected on a tax receivable that had built up
earlier in 2025. That will not recur, so we took it out. Our change of
long-run growth from 3% to 2% is our own judgment for DaVita, not a rule.
Counting that change first, the value goes from about $218 to about $178,
and the recheck takes it to about $160.

**Not in our value.** These point both ways:
- Cash tied up in working capital during the starting year, about $457
  million, which the filings don't explain. If it comes back, our value
  rises.
- A tax deferral in the same year, about $109 million. If it does not
  recur, our value falls by about $24 a share.
- Buybacks below our value would add per share; our value holds the share
  count fixed.

---

*A note on process: this post was written in collaboration with an AI
assistant. That should surprise no one — an automated analyst pipeline is
what this site is. The valuation model, the numbers, and the sensitivity
runs come from that pipeline; the assistant also helped assemble the fact
base, check claims against the filings and a value investor's critique,
research the competitor, and draft passages of this post. The thesis, the
judgment calls, and the final words are mine. It ships under my name
because the responsibility is mine — including any errors.*
