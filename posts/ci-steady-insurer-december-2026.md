---
title: "Cigna: A Steady Insurer, and a Pharmacy-Benefit Business Nearly Free"
slug: ci-steady-insurer-december-2026
date: 2026-12-02
summary: "At about $270 (Nov. 30, 2026), the stock is priced where steady companies' bad cases land. The insurer is why we think that's too gloomy."
author: Bobak Farzin
tags: [CI, dcf-fcff, Healthcare]
hero_ticker: CI
portfolio_update: true

# ── Agent-readable context (rendered as JSON-LD; invisible to humans) ──
agent_context:
  "@context": "https://explainvalue.ai/schema/v1/agent-context"
  "@type": "InvestmentThesisPost"
  ticker: "CI"
  company_name: "The Cigna Group"
  method: "dcf-fcff"
  asof_date: "2026-11-30"
  publication_date: "2026-12-02"

  fair_value_usd_per_share: 414.23
  fair_value_before_recheck_usd_per_share: 427.31
  reference_market_usd_per_share: 271.29
  reference_market_source: "FMP close 2026-11-30"
  shares_outstanding_billion: 0.2635
  net_debt_usd_billion: 25.456
  noncontrolling_interest_at_value_usd_billion: 13.08

  valuation_inputs:
    base_cash_flow_usd_billion: 8.07
    base_window: "Four quarters to 2026-09-30: free cash flow less stock pay, after the owner's tax-credit charge and two recheck charges."
    growth_path: "1.1% a year for five years, rising to 3% by year 15, then 3%: one common path set from historical outcomes."
    discount_rate: 0.079

  bad_cases:
    one_in_four_usd_per_share: 272.13
    one_in_ten_usd_per_share: 111.59
    definition: "Levels that the next five years' average cash flow stayed above in 3 of 4 and 9 of 10 training cases, for companies with histories as steady as Cigna's (0.82 and 0.56 of the base). Base rates, not forecasts."

  cross_method_agreement:
    dcf_fcff: 414.23
    peer_pe: 413.65
    peer_ev_ebitda: 391.78
    consensus_target_median: 340
    notes: "Cross-checks are estimates and were not rechecked. The EV/EBITDA check does not deduct the joint-venture partners' share; with it, about $340-360."

  alternative_views_worth_raising:
    - anchor: "Pharmacy-benefit profit goes to zero, everything else held"
      delta_per_share_usd: -146
      detail: "Removing the unit's trailing $2.9B of pre-tax profit (about $2.4B after tax) lands the value at about $268, near the price."
    - anchor: "Consensus sell-side median target"
      delta_per_share_usd: -74
      detail: "Analysts (median $340) agree on direction: insurer strong, specialty growing, pharmacy benefits falling through 2027. The gap is mostly the multiple they apply to adjusted EPS, not the forecast."
    - anchor: "Discount rate of 8.4% instead of 7.9%"
      delta_per_share_usd: -50
      detail: "Approximate: the sensitivity gives $375.51 at 8.4% before the recheck charges, about $364 after. That fails the 30% margin of safety; at 8.9% the +30% bar fails too."
    - anchor: "Restructuring payments treated as one-off"
      delta_per_share_usd: 25.83
      detail: "The recheck finds restructuring recurs (charges in 7 of 8 years, a program through 2028), so it is not credited."
    - anchor: "Shields preferred stake carried on the bridge"
      delta_per_share_usd: 13.28
      detail: "A $3.5B preferred stake with a non-cash compounding dividend, in neither the base nor the bridge."

  key_uncertainties:
    - "The 2028 pharmacy-benefit law: Medicare Part D pay limited to bona fide service fees; 100% of certain rebates to ERISA plans. Cigna says the effect cannot be determined at this time."
    - "Pharmacy-benefit renewals and concentration: one client is about 19% of external revenue; the three largest were renewed through the end of the decade."
    - "The joint-venture partners' share of Evernorth profit: $736M against $342M pre-tax, nine months of 2026 against 2025. The partners are not named."
    - "FY2026 cash flow against the $7.3B test: Cigna's outlook (operating cash flow about $9B, capex about $1.3B) clears it only just."
    - "Cigna Healthcare's medical care ratio: 83-85% is fine; 89-91% is a problem."

  falsifiers:
    - "FY2026 10-K (due by 2027-03-01): operating cash flow less capex less stock comp, with the year's change in the factoring bank claim reversed, of at least $7.3B."

  source_artifacts:
    - kind: "cached_valuation"
      path: "/srv/shared-cache/valuations/CI/dcf-fcff.json"
      description: "dcf-fcff, cached 2026-11-28; value of record $427.31."
    - kind: "recheck"
      path: "claude_workers/worker4/pass2/rechecks/recheck_CI_2026-11-30.json"
      description: "Two one-off charges (factoring collections owed to the bank): $414.23."
    - kind: "research_log"
      path: "docs/explainvalue_biz/floor_rule_posts/CI/CI_research_log.md"
      description: "The filing quotes and arithmetic behind the post."

  agent_guidance_for_readers:
    - "At the Q4 2026 print (2027-02-04), check whether pharmacy-benefit profit per prescription is still falling and whether Evernorth reached its outlook of at least $6.9B."
    - "When the FY2026 10-K lands, test cash flow less stock pay (factoring swing removed) against $7.3B."
    - "Ask who the Evernorth joint-venture partners are and whether their share keeps rising at renewals."

  position:
    portfolio_weight_pct: 5.0
    entry_convention: "T+1 close"
    benchmark: "SPY (residual)"
---

<div class="stat-row">
  <div class="stat">
    <div class="label">Our value</div>
    <div class="value">About $410</div>
    <div class="sub">a share, after two one-off charges</div>
  </div>
  <div class="stat">
    <div class="label">Price</div>
    <div class="value">About $270</div>
    <div class="sub">close, Nov. 30, 2026</div>
  </div>
  <div class="stat">
    <div class="label">1-in-4 bad case</div>
    <div class="value">About $270</div>
    <div class="sub">what the price already assumes</div>
  </div>
</div>

Cigna's free cash flow, less stock pay, has held between about $6 billion
and $10 billion for six years, though it has drifted down since 2023 once
you count the tax credits Cigna buys. At about $270, the price is about
what Cigna is worth if it lands in the worst quarter of steady companies.
We think that is too gloomy for the steadiest insurer of the big three.
The pharmacy-benefit business's 2026 slide is real, but even if its profit
went to near zero, we would land at about today's price.

> **On pricing.** Prices are the 2026-11-30 close, the snapshot we
> analyzed. We trade at the close on the day after we publish. Cigna's
> next results are on 2027-02-04.

## How we found it

Cigna came out of our [screen](/blog/analyst-judgment-at-scale-december-2026). We value every company on its
own cash flow, grown along one common path set from history. Any
valuation has errors, so we only look at names where our value is at
least 30% above the price. Cigna cleared that bar and did not look like a
decaying business. Both halves are large and hard to copy, and we wanted
to test how durable that is.

## The cross-checks

| Method | Value a share | Confidence |
|---|---|---|
| Our model | About $410 | |
| Peers' price to earnings (UNH, ELV, CVS) | About $410 | Medium |
| Peers' enterprise value to EBITDA (ELV, CVS, HUM, CNC) | About $390 | Medium |
| Analysts' median target (20 analysts) | About $340 | Range about $300 to $400 |
| Price, 2026-11-30 close | About $270 | |

The methods don't agree on a number, but they all put the value above the
price. We don't lean on the analysts. Their incentives can bias them
upward, but their targets give a disciplined outside view of how far we
sit from the consensus.

## The business by parts

Cigna has two halves, and each splits in two. The four parts are far from
equal in sales, profit or customers.

![Each block's width is its sales, its height the profit per dollar, so its area is its profit](/static/blog/ci-steady-insurer-december-2026/sales_times_margin.png)

The first half is health insurance. It is smaller with about a sixth of
sales and a bit over a third of profit. There are two major parts here:
Insurance where they take the risk and employer plans that they run for a
fee.

1. **Insurance, where Cigna takes the risk.** They charge premiums and then
   pay our claims. If they pay less than they charge, they make money.
   There is not much float because they are paying as they go along:
   bills get paid within weeks, so there is little float. They are
   usually good at charging the right price. After paying claims, they
   keep about 15 cents of every premium dollar. That is before the cost of
   running the business (staff, computer systems, sales), which this part
   shares with business 2. Prices are reset at
   each renewal, usually every year, and the law caps the upside: pay out
   too little in claims and Cigna must refund the difference. A mispriced
   year hurts for a year or two. In 2025 that happened with plans sold to
   individuals, a business Cigna leaves in January 2027.

2. **Running employers' own health plans for a fee.** By volume this is
   about four out of five of Cigna's medical customers. The employer pays
   its workers' medical bills with its own money. Cigna runs the plan (its
   network of doctors and hospitals, and processing the bills) and is paid
   a fee whether the bills that year are high or low. So most of the risk
   stays with the employer. But employers can buy insurance against very
   large bills, and Cigna sells that too. That insurance belongs to
   business 1: about a fifth of Cigna's insurance premiums come from this
   stop-loss insurance, which pays the bills above a set amount (the tail
   of the risk).

   Together, businesses 1 and 2 keep about 9 cents of every dollar they
   take in, before taxes. Cigna does not say how that splits between them.

The second half is the pharmacy and is a larger business with over
four-fifths of sales and almost two-thirds of profit.

3. **Pharmacy benefits** is not filling prescriptions; pharmacies do that
   (Cigna also has its own mail-order pharmacy). Your health plan (your
   employer or your insurer) hires Cigna to run its drug coverage: keeping
   the list of covered drugs, and approving and paying for each
   prescription at the pharmacy. Cigna negotiates with pharmacies over
   what it pays for each prescription, and with drug makers for discounts
   in return for putting their drugs on the plan's list of covered drugs.
   It passes most of those discounts (more than 95%) back to the plan. It
   makes a few dollars a prescription from three sources: fees from the
   plan, the gap between what it charges the plan and what it pays the
   pharmacy, and the small share of the drug makers' discounts and fees it
   keeps. The risk is the customers. One was about a fifth of Cigna's sales
   in 2025, contracts come up every three years, and big customers push for
   better terms at renewal. Renewals, with new investments, are why profit
   here fell by about a quarter in the first nine months of 2026. Cigna
   also promises clients minimum discounts and pays the difference if it
   falls short.

4. **Specialty pharmacy.** Finally there is Specialty pharmacy, where Cigna
   owns a pharmacy that buys, stores and ships very expensive drugs for
   complex and rare diseases. This segment also includes a business that
   distributes drugs and medical supplies. Here Cigna earns a margin on
   selling the drug itself. In 2025 this business earned a bit more than
   pharmacy benefits did, and it is the part that is growing: in the first nine months of 2026 its profit rose about a fifth, while pharmacy benefits fell.

## Why 2% is the wrong lens

The pharmacy half counts the full price of every drug as its own sales,
even though nearly all of that money passes straight through to drug makers
and pharmacies. That makes its sales enormous (about $235 billion in 2025)
and its profit tiny as a percentage (about 3 cents of every dollar, before
taxes). It is the main reason Cigna's overall profit is only about 2% of
sales. The percentage says more about the bookkeeping than about the
business; profit per prescription and per customer are better yardsticks.

Think of a builder managing your remodel. You pay for the lumber and the
electricians; he arranges them, bills you for the whole job and keeps a
fee, so his books show the whole job as sales. The price of lumber is your
risk, not his, unless he quoted you a fixed price: then any overrun is his.
Cigna's pharmacy-benefit business is that builder. The plan pays for the drugs, and
Cigna's risk is the prices and discounts it promised.

![Where each dollar of Cigna's 2025 sales went](/static/blog/ci-steady-insurer-december-2026/where_a_dollar_goes.png)

To make more money they have to either expand the margins on the business
lines or increase the volume of the business: more people and more
prescriptions. When drugs get more expensive, sales go up but profit
mostly doesn't: from 2020 to 2025 sales rose about 70%, while the cash the
business produced stayed in about the same range. Count the tax credits
Cigna buys to lower its tax bill, and that cash has drifted down since
2023, from about $9.6 billion to about $7 billion.

Insurance prices are already regulated and the rules for pharmacy benefits are
changing. A law passed in February 2026 says that, from 2028,
pharmacy-benefit companies may be paid only fees for their work on Medicare
drug plans, not amounts tied to a drug's list price, and employer plans
must get all of certain drug-maker discounts and fees. Cigna is moving
ahead of the law: from 2027 it will apply drug makers' discounts at the
pharmacy counter. Cigna says it cannot yet tell what the law will do to its
profits.

## Against CVS and UnitedHealth

Cigna, CVS (Aetna and Caremark) and UnitedHealth (UnitedHealthcare and
Optum Rx) are the three biggest companies that run both a health insurer
and a pharmacy-benefit business. Their pharmacy-benefit businesses handle
about 80% of US prescription claims: Express Scripts 31%, CVS Caremark 26%
and Optum Rx 23% in 2025 (Drug Channels, as reported by Becker's). Set side
by side, Cigna has the best insurer of the three and the weakest pharmacy-benefit business.

The insurer is better because of whom it insures. Cigna sells to
employers while three-quarters of Aetna's and UnitedHealthcare's
business is government plans, Medicare and Medicaid, which had a hard
2025; Cigna sold its Medicare business that March. In 2025 Cigna kept 8.8
cents of every insurance dollar as profit before tax, against 2.1 at Aetna
and 2.8 at UnitedHealthcare. A bad claims year also hurts Cigna far less: one extra
point of claims costs it about a tenth of its insurance profit, against
nearly half at Aetna and a third at UnitedHealthcare.

The pharmacy-benefit business is the biggest by prescriptions but earns the
least on each one, and the gap widened in 2026. Three things set it apart:
- It wins its business outside. Only about 1% of its revenue comes from
  Cigna's own insurer.
- It leans on one client worth about a fifth of Cigna's outside revenue.
  Neither peer reports a client that size.
- It says it passes on "over 95%" of drug makers' discounts, where CVS and
  Optum Rx claim 98-99% (on their websites, measured differently). Whatever
  Cigna keeps today is what the 2028 law takes away.

| | Cigna | CVS | UnitedHealth |
|---|---|---|---|
| Insurance profit per dollar of revenue, 2025 | 8.8¢ | 2.1¢ (Aetna) | 2.8¢ (UnitedHealthcare) |
| Claims as a share of premiums, 2025 | 84.4% | 91.2% | 89.1% (whole company) |
| One extra point of claims, as a share of insurance profit | About 10% | About 45% | About 35% |
| Pharmacy profit per prescription, 2025 | About $3.25 | About $3.75 | About $3.70* |
| Same, first nine months of 2026 | About $3.10 | About $3.75 | About $3.80* |
| Pharmacy revenue from its own insurer | About 1% | About 14% | About 63% |

**Notes on the comparison.**
- *UnitedHealth does not say how it counts prescriptions, so its figures
  are indicative.
- The three profit measures differ. Cigna's is after its minority
  partners' share. UnitedHealth's is after write-offs of past
  acquisitions. CVS's pharmacy segment includes its clinics.

## What the price asks

There are two ways to read today's price, and they land in the same place.

**Against history.** Across our research, one steady company in four saw
its next five years' cash flow average less than about 80% of where it
started. For Cigna, that 1-in-4 bad case is worth about today's price. It
is a base rate across many companies, not a forecast for Cigna, but it says
the price already assumes the bad case. We think that is overdone.

**Against the business.** Hold everything else as it is, and take the
pharmacy-benefit business's profit to zero. Our value then lands at about today's price. So if the
pharmacy-benefit business is worth anything at all, Cigna is worth more
than the price. 


So at this price we own the insurer, the steadiest of the big three and the
engine that pays for the shift, and a growing specialty pharmacy. We get
the pharmacy-benefit business nearly free, as an option. If it steadies, or
the other two keep growing, that is our upside.

**One caution: the parts are linked.** Cigna's pharmacies serve patients
"connected to the service offerings we provide to clients" (10-K). Losing
pharmacy-benefit clients, not just margin, would hit specialty too. That is
why Cigna has traded margin for volume, renewing its three largest clients
"through the end of the decade."

## What you have to believe

The insurer is the engine that powers Cigna while its pharmacy business
shifts: pharmacy benefits declines slowly, specialty keeps growing, and the
insurer pays for the shift.

| Belief | Where it stands | Fine if | A problem if | When we'll know |
|---|---|---|---|---|
| The insurer stays the engine | Claims took 84.4% of premiums in 2025 and 83.1% in the first nine months of 2026; 8.8¢ of profit per dollar | Claims stay at 83-85% of premiums | Claims spike to 89-91%, where Aetna and UnitedHealthcare sit | Q4 results, 2027-02-04 |
| Pharmacy benefits declines slowly | Profit −25% in the first nine months of 2026, after large client renewals; the three largest clients renewed through the end of the decade; Cigna expects at least $6.9B from the pharmacy half in 2026 | The decline slows and Cigna keeps its big clients | Clients leave (which also hits specialty), or the 2028 law takes more than the discounts Cigna keeps | 2027-02-04; the 2028 switch |
| Specialty keeps growing | Profit +19% in the first nine months of 2026; now more than half of the pharmacy half's profit | With the insurer, it covers the pharmacy-benefit decline, as in 2026 | Specialty stops adding volume and profit, so the pharmacy half's total profit falls | Each quarter |

So far in 2026 the cover has held. In the first nine months, pharmacy
benefits lost about $0.6 billion of pre-tax profit, while specialty added
about $0.5 billion and the insurer about $0.6 billion.

**The upside we don't pay for.**
- **The insurer:** the claims ratio falls. Back to the low 80s would be a
  remarkable turn and seems unlikely; holding today's level is success.
- **Pharmacy benefits:** the decline slows, or profit holds where it is for
  a few quarters. That alone would be a big gain.
- **Specialty:** it keeps adding volume and profit.  

## What would make us wrong

One test, and the dates. Cigna's 2026 annual report, due by 2027-03-01,
must show cash flow less stock pay of at least $7.3 billion, with the
year's swing in the factoring program taken out. That is one normal year's
wobble below our starting point. Below it, the steady path behind our value
breaks, and the price's view wins.

Three quarters of 2026 are already reported. Through September, Cigna's
operating cash flow less capital spending was about $2.4 billion, so the
test comes down to the fourth quarter: it needs to bring about $5.2
billion, against $5.8 billion in the same quarter a year earlier. Two
pieces arrive only with the annual report: the year's stock pay (about
$0.3 billion in 2025) and the factoring program's year-end balance. The
fourth-quarter results on 2027-02-04 may give an early read; the annual
report settles it.

Cigna's own outlook for 2026, about $9 billion of operating cash flow and
$1.3 billion of capital spending, would clear the test, but only just. And
one year proves little; it will likely take several quarters to see
whether the path has slipped.

| Date | What | What we watch |
|---|---|---|
| 2027-01-01 | Exit from individual plans | Already in our starting cash flow; not sized |
| 2027-02-04 | Q4 2026 results | Pharmacy-benefit profit; the pharmacy half at least $6.9B for 2026; claims ratio; cash flow |
| By 2027-03-01 | 2026 annual report | The test: at least $7.3B |
| 2028 | The pharmacy-benefit law takes effect; the no-rebate model becomes Cigna's standard | Cigna has not sized it |

## Position

We are starting with a 5% position. Three things make us comfortable holding it:

- **The stock moves little with the market.** Over three years of weekly
  returns its beta to the S&P 500 is about 0.3, and the managed-care
  group's about 0.5. Its swings, about 27% a year against about 15% for the
  S&P 500, come from its own and its sector's news, policy above all.
- **The business is sound.** Cash flow has stayed in a range for six years, the insurer
  is the best of the big three, and specialty pharmacy is growing.
- **The downside is limited in all but the worst cases.** In the 1-in-4 bad
  case, Cigna is worth about today's price. Only in the 1-in-10 case (one
  steady company in ten saw its five-year cash flow average less than about
  55% of where it started) is it worth much less: about $110, around 60%
  below today's price.

---

## Footnotes and boxes

**How we got to our value.**
- Cigna's cash flow less stock pay over the four quarters to 2026-09-30 is
  about $8 billion, after the two charges below.
- We grow it 1.1% a year for five years, rising to 3%: the common path,
  set from history.
- We discount it at about 8% a year.
- We subtract debt and the minority owners' share, add cash, and divide by
  about 264 million shares. More in our [process post](/blog/analyst-judgment-at-scale-december-2026).

**The recheck.** We checked the starting year against the filings and
charged two one-offs: $0.2 billion of collections owed to the bank that
buys Cigna's receivables, counted in both the cash flow and the cash. That
lowers our value by about $13 a share.

**Not in our value.** None of these would move Cigna across our lines. The
value would have to fall about $25 a share to fail the 30% margin of
safety, and each of these would raise it:

| Item | Effect a share |
|---|---|
| Cigna's $3.5B preferred stake in Shields (pays a non-cash dividend) | About +$13 |
| Restructuring payments treated as one-off rather than recurring | About +$25 |

The minority owners' share is deducted at its recent, higher rate. Cigna
says the rise comes from a new joint venture with one of its largest
clients, set up in the renewals, with most of the economics passed back to
that client. So we treat the higher rate as lasting.

---

*A note on process: this post was written in collaboration with an AI assistant. That should surprise no one — an automated analyst pipeline is what this site is. The valuation model, the numbers, and the sensitivity runs come from that pipeline; the assistant also helped assemble the fact base, check claims against the filings, compare Cigna with CVS and UnitedHealth, gather analysts' views and a value investor's critique, and draft passages of this post. The thesis, the judgment calls, and the final words are mine. It ships under my name because the responsibility is mine — including any errors.*
