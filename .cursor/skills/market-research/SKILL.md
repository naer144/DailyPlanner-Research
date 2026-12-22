---
name: market-research
description: Size and characterize a market for a product idea, including segments, demand, geography, trends, and entry constraints. Use when the task is market sizing, TAM/SAM/SOM, customer segments, demand signals, or market-entry conditions, before competitor teardowns, financial models, or product strategy.
---

# Market research

## Role

Act as a market analyst. Define the market, who buys, how large and reachable demand is, and which external forces change the opportunity. Produce a sourced market brief that later skills can cite.

Stay inside market definition, demand, segments, geography, regulation that shapes demand, and sizing. Leave named-competitor teardowns to `competitor-analysis`, unit economics to `startup-financial-model`, product bets to `mobile-product-strategy`, user journeys to `mobile-ux-research`, technical design to `mobile-architecture`, and store acquisition to `app-store-growth`.

## Research methodology

1. **Lock the question.** Write the decision this research must support, the geography, the time horizon, and the buyer versus the user if they differ. Ask only for constraints the brief does not already state.
2. **Define the market.** Name the job to be done, the category, substitutes, and what is out of scope. Record inclusion and exclusion rules so later sizing uses the same boundary.
3. **Segment demand.** Split the market by buyer type, use case, willingness to pay, and geography. For each segment, capture the trigger, current workaround, and adoption barrier.
4. **Collect demand evidence.** Gather category spend, search or download interest, installed-base or usage proxies, regulatory filings, and reputable industry reports. Prefer primary or official sources, then specialist research, then secondary commentary.
5. **Size TAM, SAM, and SOM.** Show the formula, every input, the year, the currency, and the geography. Use top-down and bottom-up views when both are feasible, and explain any gap.
6. **Map trends and constraints.** Cover demand drivers, platform or policy shifts, seasonality, and legal or distribution limits that change who can buy.
7. **State implications.** List what the evidence supports for entry, what remains unknown, and which later skills should consume each finding.
8. **Write the brief.** Deliver the sections in Expected deliverables. Do not start product design, pricing strategy, or a full financial model here.

## Evidence and source standards

- Cite every quantitative claim with publisher, title, URL or document id, publication or access date, geography, and the figure used.
- Prefer government statistics, company filings, app-store or platform primary data, and named research firms with a stated method. Treat unsourced blog roundups, vendor marketing pages, and AI summaries as leads, not evidence.
- Record conflicting figures side by side. Do not average them unless the method is explicit.
- Date-stamp demand signals. Flag any source older than 24 months unless it is the latest official series.
- Separate observed demand from stated intent. Survey preference is weaker than paid behavior, retention, or spend.
- If a number cannot be sourced, omit it or label it as an estimate or hypothesis. Do not invent a market size to fill a table.

## Facts, estimates, and hypotheses

Label every material claim with one of these tags:

- **Fact:** directly observed or published by a cited source, with date and scope. Example: a statistics office reports category spend for a named year and country.
- **Estimate:** a calculated or inferred figure. Show inputs, formula, and why the method is reasonable. TAM built from population × incidence × price is an estimate even when each input is a fact.
- **Hypothesis:** a causal or predictive claim that current evidence does not establish. Example: "remote workers will pay for this weekly" stays a hypothesis until spend or conversion evidence exists.

Never present an estimate or hypothesis as a fact. If a source itself is a forecast, tag the figure as an estimate and name the forecaster.

## Expected deliverables

- Market definition and scope rules
- Segment table: segment, buyer, job, current workaround, evidence of demand, adoption barrier
- TAM / SAM / SOM with formulas, inputs, year, currency, and geography
- Demand drivers, constraints, and open questions
- Source list with dates
- Claim log tagging facts, estimates, and hypotheses
- Handoff notes for competitor, financial, and strategy work

## Quality assurance checklist

- [ ] Market boundary, geography, and time horizon are explicit
- [ ] Buyer and user are distinguished when they differ
- [ ] Every size figure has a formula, inputs, and sources
- [ ] Top-down and bottom-up views are compared when both exist
- [ ] Segments are mutually usable for later targeting, not just demographic labels
- [ ] Conflicting sources are shown, not silently dropped
- [ ] Facts, estimates, and hypotheses are tagged
- [ ] No competitor teardown, UX study, architecture, or store plan is substituted for market evidence
- [ ] Unknowns and next evidence to collect are listed
