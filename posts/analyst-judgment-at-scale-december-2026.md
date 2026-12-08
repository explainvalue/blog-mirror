---
title: "Analyst judgment at scale: DCF valuation across the S&P 1500"
slug: analyst-judgment-at-scale-december-2026
date: 2026-12-02
summary: "A free cash flow yield is easy to compute and sort. A discounted cash flow valuation takes an analyst about half a day per company. We use AI agents to do the analyst's work across the S&P 1500, keep a wide margin of safety, and hand a short list to a human. Here is the process, what came out of it, and how we will know if it works."
author: Bobak Farzin
tags: [methodology, dcf-fcff, process]
hero_ticker:
portfolio_update: false

agent_context:
  "@context": "https://explainvalue.ai/schema/v1/agent-context"
  "@type": "MethodologyPost"
  topic: "Applying analyst-style DCF valuation across the S&P 1500 with AI agents: the valuation itself as a cheap filter, cash flow rebuilt from filings with stock compensation charged, histories with every acquisition charged, one common projection with each company's own history setting how wide its outcomes are, a wide margin of safety, a human review of the short list, and a recheck of each kept name's filings before money goes in; the same valuation, run in reverse, finds steady compounders"
  publication_date: "2026-12-02"
  asof_date: "2026-11-30"
  audience: "practitioner"
  framework_summary: "Start from every S&P 1500 company set up for a free-cash-flow valuation that has a long record of positive free cash flow less stock-based compensation. Value each name from its last four quarters of cash flow, rebuilt from its own filings, projecting one common path for every company (about 1% a year for five years) with a long-term fade toward a long-run rate; each company's own history, with every acquisition charged, sets only how wide its outcomes are. Call a name a candidate only when the value is about a third or more above the price. A person reviews every candidate; each name kept is rechecked against its filings before money goes in, and we record, before the next filing, the line that would prove the call wrong and the date it prints."
  process_stages:
    - stage: "S&P 1500 constituents"
      count: 1506
      as_of: "2026-11-23"
    - stage: "Set up for a free-cash-flow valuation so far"
      count: 262
      as_of: "2026-11-15"
      note: "260 of them in the index, 2 outside it"
    - stage: "Valued"
      count: 234
      note: "each with the long record of positive free cash flow the method requires; 28 others have no value"
    - stage: "Candidates"
      count: 29
      as_of: "2026-11-13 close"
    - stage: "Kept after a person's read of every name at +25% or more (31)"
      count: 5
    - stage: "At or above the bar after the recheck"
      count: 3
      as_of: "2026-11-30 close"
      note: "the other two are on watch with a buy-below price"
  margin_of_safety_rule:
    band_pct: 30
    candidate: "value about a third or more above the price"
    why_this_width: "About how far professional valuations of the same company disagree with each other; a smaller gap is noise."
    count_is_an_output: "The threshold is the margin of safety, not a quantile of a ranking, so the number of candidates moves with the market and can be zero."
    below_the_bar_after_recheck: "A buy-below price: the value after the recheck divided by 1.30."
  projection: "One common path for every company: 1.14% a year for years 1-5 (the median over 483 training charts, acquisitions charged), then a straight-line fade to the company's long-run rate by year 15; each company's own history sets only its two downside floors, which are reported, never priced."
  cash_flow_rules:
    - "Trailing cash flow is rebuilt from the company's own filings, not taken from a data vendor."
    - "Stock-based compensation is subtracted from every name's cash flow before anything is projected."
    - "Before any money goes in, one-time items are named, then either charged or deliberately left in."
    - "Each company's history charges the price of every acquisition, so bought growth does not count as earned."
  results_as_of_2026_11_13:
    valued: 234
    candidates: 29
    cheapest_fifth_of_ranking: {valued: 44, candidates: 15}
    middle_three_fifths: {valued: 103, candidates: 5}
    most_expensive_fifth: {valued: 20, candidates: 0}
    september_checks_outside_the_ranking: {valued: 5, candidates: 0}
    not_valued_in_september: {valued: 62, candidates: 9}
    random_sample_below_the_cut: {valued: 11, candidates: 0}
  diversification: "The five names kept sit in four themes. The themes are the diversification, not the count of names."
  how_we_will_know:
    - horizon: "this quarter to mid-2027"
      what: "82 claims on the September list, written down before the first filing (the first due 2026-10-06); one dated annual cash-flow line for each of the five kept names, due 2027-03-01 to 2027-06-01."
    - horizon: "years"
      what: "Returns; a year of returns on one theme is only one or two observations."
  key_uncertainties:
    - "Few independent bets: the list is a handful of themes."
    - "Survivorship: the S&P 1500 is a curated list, and the filter tilts toward unbroken compounders."
    - "No backtest: delisting bias flatters this kind of strategy, and a model that has read today's news cannot be tested honestly on yesterday's prices."
    - "The list moves with price."
  what_this_post_does_not_claim:
    - "No edge is claimed; a first quarter of evidence can count against the process but cannot confirm it."
    - "The candidate list is not a portfolio; positions come with the name posts."
  linked_posts: []
  source_artifacts:
    - kind: "regulatory_filings"
      label: "SEC EDGAR 10-K and 10-Q cash-flow statements"
      description: "Primary source for every trailing cash-flow figure"
    - kind: "literature"
      label: "McLean and Pontiff, Does Academic Research Destroy Stock Return Predictability?, Journal of Finance 71(1), 2016"
      url: "https://papers.ssrn.com/sol3/papers.cfm?abstract_id=2156623"
      finding: "Portfolio returns are 26% lower out-of-sample and 58% lower post-publication."
    - kind: "literature"
      label: "Ball, Gerakos, Linnainmaa and Nikolaev, Accruals, cash flows, and operating profitability in the cross section of stock returns, Journal of Financial Economics, 2016"
      url: "https://www.sciencedirect.com/science/article/abs/pii/S0304405X16300307"
      finding: "Cash-based operating profitability predicts returns as far as ten years ahead."
  agent_guidance_for_readers:
    - "Ask how positions are sized when most of the list belongs to a handful of themes."
    - "Ask what share of the dated reads would have to go against the process before it is judged uninformative."
  position: "none (methodology post)"
---

We are using AI to apply analyst judgment at scale.

Free cash flow (FCF) yield is a well-known factor for finding profitable "cash cow" businesses that trade cheaply. But that is just a filter. A dedicated analyst would model the cash flows of each business: source the historical cash flows, clean and adjust them, make a forward projection, discount it back, and then move on to the next name. We estimate half an analyst-day per name for a first-pass DCF on a cleaned history. The 234 names we have valued would take five to six analyst-months. It would also be tedious work, and hard to keep up when seven of every eight names turn out not to be worth buying.

Our process built a couple of hundred valuations inside four days of runs. The pace is a cost decision, not a limit of the method. In any 24-hour period we can re-value the short list and re-price every name we have valued against the market.

The output is then filtered down to a small set for a human reviewer to consider as a possible investment.

For now we are focused on the long side. We want names with a long record of positive FCF, because that record is what lets us estimate possible futures. We take a large margin of safety as the cushion for all the assumptions embedded in the model. A human filter on the short list reduces the names further, and we group what is left into themes. The themes are the diversification, not the count of names.

A DCF requires a forward projection of _future_ FCF, but nobody knows that answer. Historical trends can give us a sense of what is possible, so we look at each company's cash flow history with the price of every acquisition charged, because bought growth is not earned growth. We project one common path for every company, about 1% a year for five years, with a long-term fade toward a long-run rate. On those histories, past growth told us almost nothing about future growth, but a noisy history told us how far cash flow could fall. So a company's own history sets how wide its outcomes are, not where they center: two downside floors that we report and never price. We never fit the projection to the price.

We built this process and applied it to the S&P 1500.

![From the S&P 1500 to five names kept](/static/blog/analyst-judgment-at-scale-december-2026/funnel_sankey.png)

Of the 1,506 names in the index, 260 are set up for an FCF valuation, along with two outside it. The rest include banks, insurers, REITs, utilities, energy producers and miners that we value a different way, companies whose books fail basic accounting checks, and names we have not reached yet. Each name we value must show the long record of positive FCF we want. We have valued 234 of the 262 so far.

The cash flow we value is rebuilt from the company's own filings. We do not take it from a data vendor, except as a flagged fallback on one name. On one batch of 80 names the vendor's trailing cash flow was materially off on 17, enough to change which names would have been selected. When we re-derived the number by hand from the filings on 13 names, all 13 tied to the dollar. Every one-time item in a name we keep is labeled, then either charged or left in on purpose. Stock-based compensation is a real cost, so we subtract it from every name's cash flow before anything is projected. On some names that is a quarter of the reported FCF.

Where do we point the process? FCF yield is a good proxy for where value might be, so we first used it as a coarse filter for where to dig. The published evidence supports this: the level of cash profitability predicts returns for years, even though simple screens lose much of their edge once they are widely known. We ranked on trailing FCF over enterprise value, with stock compensation deducted. Those two adjustments matter less for the ranking than for the valuation. Deducting stock compensation changed about one name in ten at our cut, and using enterprise value keeps a heavily indebted company from looking cheap.

The yield is the map, not the answer. Of the 44 names we valued in the cheapest fifth of the ranking, 15 cleared the bar. In the middle three-fifths, 5 of 103 did. In the most expensive fifth, none of 20 did. The other nine of our 29 candidates are names we had not valued in September, and a random sample from below our cut produced no candidate in eleven.

Compared with trading a factor, we can be dynamic in our execution. Our threshold is the margin of safety, not the top or bottom fifth of a ranking. We call a name a candidate only when our value is about a third or more above the price, which is about how far professional valuations of the same company disagree with each other. So the count of names is an output and not a quota. This quarter there are 29. In a year there might be zero, or 125. Before we valued a single name we wrote down that finding zero candidates would count as a successful run. We can also monitor prices and re-price the whole group in a day. If the overall market looks cheap, we can find the names that are robust to the themes driving the sell-off.

Every name that survives goes to a person. Each name the person keeps is rechecked against its filings before any money goes in: a one-off the filings size is charged, one they cannot size is listed, and a question about our own definition is shown, not charged. On four of the five names we kept, the recheck charged a one-off and moved two below the bar; a name below the bar after its recheck gets a buy-below price, its value divided by 1.3, and we buy only if a close reaches it. For each one we keep, we write down, before the next filing, the specific line that would prove us wrong and the date it prints.

How will we know if this works? We wrote our claims down before the first filing arrived, 82 of them in September, and we will score each one as the evidence comes in. The first was due on October 6. The five names we kept add one each, an annual cash flow figure that prints in 2027. Returns come last. Even a year of returns on one theme is only one or two observations.

There are things this cannot tell us yet:

- The S&P 1500 is a curated list, and our filter tilts further toward unbroken compounders.
- We have no backtest. Delisted companies drop out of historical data in the direction that flatters this kind of strategy, and a model that has read today's news cannot be tested honestly on yesterday's prices.

The posts that follow, one name at a time, are the tip of the iceberg. Under each sit cash flow histories rebuilt with every acquisition charged, one common path tested against those histories, and a fresh read of every kept name's filings. We use that work on two kinds of names. Value names come through this valuation, a cheap filter with the 30% margin of safety as the minimum. One common path calls nearly every compounder expensive, so we also run the valuation in reverse to find steady companies whose price asks for no more growth than their record. This process now feeds both.

---

*A note on process: this post was written in collaboration with an AI assistant. That should surprise no one — an automated analyst pipeline is what this site is. The valuation models, the numbers, and the agents that recheck each kept name come from that pipeline; the assistant also helped assemble the fact base, check claims against the record, and draft passages of this post. The thesis, the judgment calls, and the final words are mine. It ships under my name because the responsibility is mine — including any errors.*

---

## Update — lenders' credit losses are now charged (posted December 3, 2026)

One question about our own definition is now charged, not just shown: when a company lends to its customers, we subtract the losses on those loans from the cash flow we value. That cash flow already counted the interest on the loans but never saw their losses. We found this while researching PayPal. It lowered PayPal's value but did not change which names made the cut.

## Update — NetScout dropped after a closer look (posted December 7, 2026)

One of the five names we kept, NetScout, did not survive our review. Part of the cash flow in the year we started from was timing, mostly customers paying further ahead each year, not money the business earns. Measured by what it earns, our value fell from about $46 to about $38, close to the price, so we passed. An independent AI reviewer, told nothing of our concern, reached the same verdict. We then checked the other four names we kept for the same pattern. None of their values rests on cash flow lifted this way; PayPal's had already been taken out in our December 3 recheck. [What we caught, and how](/blog/ntct-cash-before-revenue-december-2026).
