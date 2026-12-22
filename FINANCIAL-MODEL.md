# Financial model

Prepared: 2026-12-22  
Currency: USD unless noted  
FX for conversion only: TCMB bulletin 2026/241, 22 December 2026, USD selling rate 51.4670 TRY. GBP selling rate 65.8509 TRY, so GBP/USD = 1.2795. EUR selling rate 55.0624 TRY, so EUR/USD = 1.0699.  
Status: planning model. No product revenue exists. Every conversion, mix, churn, and CAC figure is an assumption or a category benchmark.

This model consolidates `research/04-financial-model.md` and challenges it. The earlier file remains unchanged.

## 1. What changed from the earlier financial model

| Earlier input | This model | Why |
| --- | --- | --- |
| Base MAU-to-paid conversion 3.0% | Base 2.5% | 3% of MAU was set near RevenueCat’s 2.6% North America day-35 download-to-paid median. Downloads and MAU are different denominators. 2.5% is still a hypothesis, and a less generous one. |
| Free tier caps habits at 5 and paywalls calendar read | Free daily loop includes recurrence, one reminder, and calendar read | Customer and competitor research treat paywalled basics as a complaint and calendar read as parity. |
| Infrastructure USD 50 + USD 0.010 per MAU | Supabase Pro USD 25 + a small per-MAU allowance | Supabase pricing, opened 2026-12-22: Pro is USD 25/month and includes 100,000 MAU. |
| Fixed tools and content USD 450 | Tools USD 40 + content USD 80 | The earlier allowance was high for a founder-operated launch. Both figures are assumptions. |
| Base CAC USD 40 | Base CAC USD 50 | Base install-to-paid is set at 2.0%, closer to Western Europe’s 2.0% day-35 median than to a hoped-for 2.5%. |
| AI in the paid plan at launch | AI cost USD 0 in MVP | AI is out of the first release. Later AI cost is shown separately. |

## 2. Definitions

| Term | Definition used here |
| --- | --- |
| Download | A store install. Not a user who returns. |
| Registered user | A person who created an account. The MVP allows use before registration. |
| Monthly active user (MAU) | A person who opens the app in the month. The six scales are snapshots, not a forecast that those users will arrive. |
| Paying subscriber | A MAU with an active paid plan in that month. |
| Conversion | Paying subscribers / MAU. |
| ARPU | MRR / MAU. |
| ARPPU | MRR / paying subscribers. |
| MRR | Paying subscribers × blended monthly revenue per payer, before refunds and store fees. |
| ARR | MRR × 12. Annual cash arrives up front. This model recognizes it monthly. |
| Gross margin | (MRR − refunds − store fees − infrastructure − AI) / MRR. |
| Operating result | Gross profit − support − tools − content − marketing. Founder salary is excluded. |

Do not treat 100,000 downloads as 100,000 MAU, or 100,000 MAU as 100,000 payers.

## 3. Pricing

Prices below are recommendations to test. Willingness to pay has not been measured.

| Market | Monthly | Annual | Annual USD equivalent | Position |
| --- | --- | --- | --- | --- |
| United States | USD 4.99 | USD 39.99 | 39.99 | Below TickTick annual USD 49.99 and Todoist annual USD 59.99, both rechecked 2026-12-22. Near Structured’s repeated US yearly SKU of USD 39.99. |
| United Kingdom | GBP 3.99 | GBP 29.99 | 38.37 | Below TickTick GBP 49.99 from the competitor file. UK storefront was not reopened in this synthesis. |
| Euro list, using Germany | EUR 4.49 | EUR 34.99 | 37.43 | Below TickTick EUR 49.99 from the competitor file. |
| Turkey | TRY 79.99 | TRY 599.99 | 11.66 | Near Routinery Turkey prices recorded in the earlier financial file. Far below Todoist Turkey yearly ₺1.999,00, rechecked 2026-12-22. |

Annual discount in the US: 12 × 4.99 = 59.88. Annual 39.99 is about 33% lower. Estimate.

### Free plan

- Today, create, complete, snooze, reschedule
- Recurrence, including weekdays
- One standard reminder per timed item
- Read-only calendar events
- Local use on one device
- Weekly counts for the current week

### Premium plan

- Cross-device sync and restore
- History beyond the current week
- Up to 3 reminders per item
- Alarm mode, after the device spike
- Later: widgets and a capped AI draft

### Family plan

Deferred. Any.do’s web family plan, rechecked 2026-12-22, is USD 8.33 per month billed annually for 4 members, or USD 9.99 monthly. Household sharing is a later payment reason. It is not a launch plan.

### Trial

No hard paywall trial at first launch. The free tier is the trial. A 7-day Pro trial can be tested after the free loop retains. RevenueCat reports that 71.9% of Productivity paid conversions happen on day 0. That is a reason to make the first session useful, not a reason to block the first session.

### Conversion strategy

Show Pro when the person asks for sync, history, a second reminder, or alarm mode. Do not interrupt the first completion with a paywall.

### AI packaging

AI stays out of MVP. If it is added later, include a monthly cap inside Pro rather than selling uncapped credits. Uncapped generation creates variable cost and a privacy review. Credits can be reconsidered only if capped Pro usage shows heavy users. Token prices on 2026-12-22: GPT-6 Luna standard short context USD 0.10 per million input tokens and USD 0.50 per million output tokens. https://platform.openai.com/docs/pricing

## 4. Store fees

Verified 2026-12-22:

- Apple Small Business Program: 15% for eligible developers at or under USD 1 million proceeds. https://developer.apple.com/app-store/small-business-program/
- Apple subscriptions otherwise: 30% in the first year of paid service, then 15%. Small Business Program members receive 15% regardless of that first year. https://developer.apple.com/app-store/subscriptions/
- Google Play, users in the US, UK, and EEA from 30 June 2026: auto-renewing subscriptions 10% service fee + 5% billing fee. Remaining markets, including Turkey until a later rollout: 15% on subscriptions. https://support.google.com/googleplay/android-developer/answer/112622?hl=en
- Apple Developer Program: USD 99 per year. https://developer.apple.com/programs/whats-included/
- Google Play registration: USD 25 one-time. https://support.google.com/googleplay/android-developer/answer/6112435?hl=en

The scenarios use 15% in every market. That assumes Small Business Program enrollment and treats the Google 10% + 5% structure as 15%. If Apple enrollment fails, first-year Apple proceeds fall and the model must be rerun.

Listed prices may include VAT. The model treats list price as gross bookings. That overstates proceeds where tax is included in the displayed price.

## 5. Formulas

```text
payers = MAU × conversion
ARPPU = annual_share × (annual_price / 12) + (1 − annual_share) × monthly_price
ARPU = conversion × ARPPU
MRR = payers × ARPPU
ARR = MRR × 12
refunds = MRR × refund_rate
store_fees = (MRR − refunds) × 0.15
net_revenue = MRR − refunds − store_fees
infrastructure = 25 + infra_per_MAU × MAU
AI_cost = payers × AI_cost_per_payer
gross_profit = net_revenue − infrastructure − AI_cost
gross_margin = gross_profit / MRR
support = 40 + support_per_payer × payers
operating_expenses = support + 40 tools + 80 content
CAC = (paid_share_of_replacement_installs × CPI) / install_to_paid
replacement_marketing = payers × monthly_churn × CAC
operating_result_organic = gross_profit − operating_expenses
operating_result_paid = operating_result_organic − replacement_marketing
```

Base US ARPPU:

```text
0.60 × (39.99 / 12) + 0.40 × 4.99 = 3.9955
```

Base net revenue per payer:

```text
3.9955 × (1 − 0.047) × (1 − 0.15) = 3.2366
```

Base CAC:

```text
(0.40 × 2.50) / 0.020 = 50
```

AppTweak, opened 2026-12-22, reports a 2025 US Productivity Apple Ads median CPI of USD 3.58, and all-category median CPI of USD 4.06 in the United States and USD 1.02 in Turkey. https://www.apptweak.com/en/aso-blog/apple-ads-benchmarks  
Fully paid US acquisition at that Productivity CPI and 2.6% download-to-paid would be about USD 3.58 / 0.026 = USD 138 per payer. That path does not clear RevenueCat’s Productivity year-1 realized value of USD 24.95.

## 6. Scenario drivers

| Driver | Conservative | Base | Optimistic | Status |
| --- | --- | --- | --- | --- |
| MAU-to-paid conversion | 1.5% | 2.5% | 4.0% | Assumption |
| Annual share of payers | 50% | 60% | 70% | Assumption. RevenueCat plan-mix passages conflict |
| Refund rate | 6.0% | 4.7% | 3.5% | 4.7% is the RevenueCat Productivity median, used as a planning input |
| Monthly payer churn | 10% | 6% | 4% | Assumption. Used only for replacement marketing |
| Install-to-paid | 1.5% | 2.0% | 3.0% | Assumption |
| Paid share of replacement installs | 60% | 40% | 25% | Assumption |
| CPI used | USD 3.58 | USD 2.50 | USD 2.00 | USD 3.58 is the AppTweak US Productivity benchmark. The other CPI figures are assumptions |
| Resulting CAC | USD 143.20 | USD 50.00 | USD 16.67 | Estimate |
| AI cost per payer in these tables | USD 0.020 | USD 0.012 | USD 0.008 | Estimate for a later capped AI feature. MVP AI cost is zero. The tables keep a small AI line so a later paid AI feature does not silently disappear |
| Infrastructure per MAU | USD 0.008 | USD 0.004 | USD 0.003 | Assumption on top of the USD 25 Supabase floor |
| Support per payer | USD 0.25 | USD 0.15 | USD 0.10 | Assumption |
| Blended ARPPU | USD 4.16 | USD 4.00 | USD 3.83 | Estimate from the US test prices |

Conservative ARPPU is higher because that mix has more monthly payers. Annual plans lower recognized monthly revenue and remain the better cash and retention offer.

RevenueCat facts used as context, opened 2026-12-22, https://www.revenuecat.com/state-of-subscription-apps:

- North America median day-35 download-to-paid: 2.6%. Western Europe: 2.0%.
- Freemium versus hard paywall day-35 download-to-paid: 2.1% versus 10.7%.
- Productivity year-1 realized LTV per payer: USD 24.95.
- Productivity yearly active renewal: 85.6%. Monthly active renewal: 28.2%.
- Productivity median refund rate: 4.7%.
- Productivity yearly retained subscriptions: 23%, a different metric from active renewal.
- One passage says Productivity is 77% monthly. Another says Productivity favors yearly at 77%. Neither share is used.

## 7. United States price snapshots

All figures are estimates. Marketing in these tables is replacement marketing only. Launch acquisition is in section 11.

### Base

| MAU | Conversion | Payers | ARPU | MRR | ARR | Store fees | Infra | AI | Marketing | OpEx | Gross margin | Operating result, organic | Operating result, paid replacement |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1,000 | 2.5% | 25 | 0.100 | 100 | 1,199 | 14 | 29 | 0.3 | 75 | 164 | 51.7% | −112 | −187 |
| 5,000 | 2.5% | 125 | 0.100 | 499 | 5,993 | 71 | 45 | 1.5 | 375 | 179 | 71.7% | 179 | −196 |
| 10,000 | 2.5% | 250 | 0.100 | 999 | 11,986 | 143 | 65 | 3.0 | 750 | 198 | 74.2% | 544 | −206 |
| 25,000 | 2.5% | 625 | 0.100 | 2,497 | 29,966 | 357 | 125 | 7.5 | 1,875 | 254 | 75.7% | 1,637 | −238 |
| 50,000 | 2.5% | 1,250 | 0.100 | 4,994 | 59,932 | 714 | 225 | 15.0 | 3,750 | 348 | 76.2% | 3,458 | −292 |
| 100,000 | 2.5% | 2,500 | 0.100 | 9,989 | 119,865 | 1,428 | 425 | 30.0 | 7,500 | 535 | 76.4% | 7,101 | −399 |

At 100,000 MAU, base ARR is about USD 120,000 before salary. The market file’s year-3 SOM of about USD 2.38 million would need about 49,600 payers at this ARPPU, or about 2.0 million MAU at 2.5% conversion. That scale is outside this model.

### Conservative

| MAU | Payers | ARPU | MRR | ARR | Store fees | Infra | AI | Marketing | OpEx | Gross margin | Operating result, organic | Operating result, paid replacement |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1,000 | 15 | 0.062 | 62 | 749 | 9 | 33 | 0.3 | 215 | 164 | 26.6% | −147 | −362 |
| 5,000 | 75 | 0.062 | 312 | 3,745 | 44 | 65 | 1.5 | 1,074 | 179 | 58.6% | 4 | −1,070 |
| 10,000 | 150 | 0.062 | 624 | 7,490 | 88 | 105 | 3.0 | 2,148 | 198 | 62.6% | 193 | −1,955 |
| 25,000 | 375 | 0.062 | 1,560 | 18,726 | 220 | 225 | 7.5 | 5,370 | 254 | 65.0% | 761 | −4,609 |
| 50,000 | 750 | 0.062 | 3,121 | 37,451 | 440 | 425 | 15.0 | 10,740 | 348 | 65.8% | 1,706 | −9,034 |
| 100,000 | 1,500 | 0.062 | 6,242 | 74,902 | 880 | 825 | 30.0 | 21,480 | 535 | 66.2% | 3,597 | −17,883 |

### Optimistic

| MAU | Payers | ARPU | MRR | ARR | Store fees | Infra | AI | Marketing | OpEx | Gross margin | Operating result, organic | Operating result, paid replacement |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1,000 | 40 | 0.153 | 153 | 1,838 | 22 | 28 | 0.3 | 27 | 164 | 63.5% | −67 | −93 |
| 5,000 | 200 | 0.153 | 766 | 9,191 | 111 | 40 | 1.6 | 133 | 180 | 76.6% | 407 | 273 |
| 10,000 | 400 | 0.153 | 1,532 | 18,383 | 222 | 55 | 3.2 | 267 | 200 | 78.2% | 998 | 732 |
| 25,000 | 1,000 | 0.153 | 3,830 | 45,957 | 554 | 100 | 8.0 | 667 | 260 | 79.2% | 2,773 | 2,107 |
| 50,000 | 2,000 | 0.153 | 7,660 | 91,914 | 1,109 | 175 | 16.0 | 1,333 | 360 | 79.5% | 5,732 | 4,398 |
| 100,000 | 4,000 | 0.153 | 15,319 | 183,828 | 2,217 | 325 | 32.0 | 2,667 | 560 | 79.7% | 11,648 | 8,982 |

Refunds are included in net revenue and therefore in gross margin. They are not listed as a separate column. At base 10,000 MAU, MRR is USD 999, refunds are about USD 47, and store fees are about USD 143.

## 8. Turkey and blended geography

Turkey base, same conversion and mix, prices TRY 79.99 and TRY 599.99:

```text
ARPPU = 0.60 × (11.6578 / 12) + 0.40 × 1.5542 = 1.2046
```

| MAU | Payers | MRR | ARR | Operating result, organic |
| --- | --- | --- | --- | --- |
| 10,000 | 250 | 301 | 3,614 | −22 |
| 100,000 | 2,500 | 3,011 | 36,137 | 1,449 |

A Turkey-only base produces about 30% of the US-price revenue. Turkey can support learning. It does not carry the same revenue per payer.

A blended mix, assumption 40% US, 20% UK, 20% euro, 20% Turkey, gives ARPPU of about USD 3.39. At 10,000 MAU and 2.5% conversion, MRR is about USD 847 and ARR about USD 10,170. Organic operating result is about USD 421. Paid replacement remains negative.

## 9. Unit economics

| Metric | Conservative | Base | Optimistic |
| --- | --- | --- | --- |
| ARPPU | USD 4.16 | USD 4.00 | USD 3.83 |
| Net revenue per payer per month | USD 3.32 | USD 3.24 | USD 3.14 |
| CAC | USD 143 | USD 50 | USD 16.67 |
| Payback, CAC / net monthly revenue | 43 months | 15 months | 5 months |
| Simple LTV, net monthly / churn | USD 33 | USD 54 | USD 79 |
| LTV / CAC on that simple LTV | 0.23 | 1.08 | 4.71 |

LTV is unqualified as a forecast. The simple ratio is shown only if the churn assumption holds. On the category benchmark, year-1 realized value of USD 24.95 does not cover a USD 50 base CAC.

## 10. Break-even

Fixed monthly costs in this model: Supabase 25 + support floor 40 + tools 40 + content 80 = USD 185.

| Case | Break-even MAU, organic hold | Break-even MAU, paid replacement |
| --- | --- | --- |
| Conservative | about 4,900 | Not reached. Contribution after paid replacement is negative |
| Base | about 2,500 | Not reached. Contribution after paid replacement is slightly negative |
| Optimistic | about 1,600 | about 2,000 |

These points exclude founder salary. A founder drawing USD 3,000 per month would need roughly USD 3,000 / contribution-per-MAU additional MAU. In the base organic case, contribution is about USD 0.073 per MAU, so a USD 3,000 salary would push organic break-even to roughly 44,000 MAU. That salary figure is an illustration, not a known founder requirement.

Break-even conditions:

1. Acquisition stays mostly organic.
2. Conversion is at least near the base 2.5% of MAU, or price and retention compensate.
3. Apple Small Business Program enrollment holds the 15% fee.
4. Reminder failures do not drive refunds above the modeled rate.
5. Founder salary is outside the early cash plan, or user scale is far above the tables.

## 11. Investment to reach MVP and the first 12 months

Cash figures below are planning allowances. They are assumptions except where a fee is cited.

| Item | Amount | Status |
| --- | --- | --- |
| Validation before code: landing page, prototype, interview incentives, small waitlist ads | USD 1,500–3,000 | Assumption |
| Apple Developer Program | USD 99 | Verified fee |
| Google Play registration | USD 25 | Verified fee |
| Test devices if the founder does not already have a current iPhone and a current Android phone | USD 0–800 | Assumption |
| Supabase Pro for 12 months | USD 300 | USD 25 × 12, from the pricing page |
| Domain, email, crash reporting | USD 200 | Assumption. Crashlytics is listed as no-cost on the Firebase pricing page opened 2026-12-22 |
| Legal and privacy review for Turkey, UK, and EU | Unknown | No quote was obtained. Do not launch those markets without this review |
| Founder-built MVP labor | Founder time | Not converted to a salary in this model |
| Contracted MVP build | Unknown | No vendor quote was obtained. A contracted build would be the largest cash item and is not estimated here |
| Capped paid acquisition tests after retention is readable | USD 1,500 | Assumption |
| Content and store listing | USD 960 | USD 80 × 12, assumption |

Founder-built cash plan, excluding salary, legal, and devices: about USD 4,600–6,100 for validation plus the first 12 months of the lean operating items above.  
Add legal review and any device purchase before treating that range as complete.

If the MVP is contracted, the investment is unknown until quotes exist. Do not use a fabricated development cost.

The earlier market SOM is not a funding target. Reaching 100,000 MAU is a distribution problem. The tables show economics if that MAU exists.

## 12. What the model supports

A lean freemium product can cover modeled cash costs at a few thousand retained MAU if acquisition is organic and founder salary is outside the model. It does not support paid growth at current US productivity install costs. At 100,000 MAU, base ARR is about USD 120,000. That is a small software business. It is not a venture-scale outcome unless conversion, retention, and distribution all beat the base case.

The first money to spend is validation, reminder reliability, and a small price test. A large acquisition budget is not supported.
