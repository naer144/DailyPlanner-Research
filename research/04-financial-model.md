# Financial model and business strategy: personal daily planner

Status: complete for business-model, pricing, and scenario modeling. No application development was started.

Prepared: 2026-12-22  
Access date for web sources and store prices: 2026-12-22  
Working currency: USD. Local list prices are shown in TRY, USD, GBP, and EUR.  
FX used for conversion only: TCMB bulletin 2026/241, 22 December 2026, USD selling rate 51.4670 TRY; ECB euro reference rates, 22 December 2026, EUR/USD 1.0690 and EUR/GBP 0.83609. Implied GBP/USD = 1.2786.  
Horizon: steady-state monthly snapshots at six active-user scales. This is a planning model of assumed results. Measured product results do not yet exist.  
Decision this brief supports: whether the app can be a viable paid business, which price and model to test first, and what must be measured before heavier spending.

Claim tags:

- **Fact:** published or observed on the cited page, with date and scope.
- **Estimate:** calculated from stated inputs. Formula shown.
- **Hypothesis:** a planning assumption the current evidence does not establish.

---

## 1. Executive summary

The business is commercially attractive only as a lean subscription product with mostly organic acquisition. It is a weak business if growth depends on paid installs at current US productivity advertising costs.

Recommended model: freemium, one paid Pro tier, annual plan as the default offer, monthly plan as the comparison, local prices in Turkey. Lifetime purchase, a paid download, a family plan, and a three-tier ladder are deferred.

Prices to test first:

| Market | Monthly | Annual | Why this band |
| --- | --- | --- | --- |
| United States | USD 4.99 | USD 39.99 | Below TickTick annual USD 49.99 and Todoist annual USD 59.99; near Structured’s most repeated US yearly SKU of USD 39.99 |
| United Kingdom | GBP 3.99 | GBP 29.99 | Below TickTick GBP 49.99 and Todoist GBP 59.99; above Structured’s repeated UK yearly SKU of GBP 17.99 |
| Euro area, using Germany | EUR 4.49 | EUR 34.99 | Below TickTick EUR 49.99 and Todoist EUR 59.99; above Structured’s repeated German yearly SKU of EUR 19.99 |
| Turkey | TRY 79.99 | TRY 599.99 | Near Routinery’s Turkey App Store prices of TRY 79.99 monthly and TRY 579.99 yearly; below TickTick TRY 1,199.99 yearly |

These prices are recommendations to test. Willingness to pay at these prices has not been measured.

Base-case planning outputs, tagged Estimate, using US list prices, 3% of monthly active users paying, and a 60/40 annual/monthly mix:

| Monthly active users | Paying subscribers | MRR | ARR |
| --- | --- | --- | --- |
| 1,000 | 30 | USD 120 | USD 1,438 |
| 10,000 | 300 | USD 1,199 | USD 14,384 |
| 50,000 | 1,500 | USD 5,993 | USD 71,919 |
| 100,000 | 3,000 | USD 11,987 | USD 143,838 |

At 100,000 monthly active users, base ARR is about USD 144,000. The market brief’s year-3 SOM hypothesis of about USD 2.4 million would require about 50,000 payers at this ARPPU, or about 1.65 million monthly active users at 3% conversion. That scale is outside this model.

Primary audience to serve first: adults who already keep a phone calendar and still split habits, chores, work, or training across other tools. The first paid feature should be the combined daily loop: calendar on the day timeline, unlimited recurring habits and routines, and stronger reminders. AI planning should stay optional and capped.

Paid acquisition does not clear a healthy payback in the base case. Base blended CAC is modeled at USD 40 per payer. RevenueCat’s Productivity year-1 realized value per payer is USD 24.95. Organic retention has to carry the launch.

---

## 2. Research inputs, gaps, and contradictions

### 2.1 What was read

| Input | Status on 2026-12-22 | Use in this brief |
| --- | --- | --- |
| `research/01-market-analysis.md` | On `main` | Market boundary, segments, TAM/SAM/SOM, subscription benchmarks, Turkey inflation |
| `research/02-competitor-analysis.md` | On `main` after PR #3 | Competitor set, US/UK/Germany prices, free-tier gates, review themes |
| `research/03-customer-research.md` | Present on open PR #2 branch `cursor/customer-discovery-research-6df5`. Absent from `main` at the time of writing | Payment reasons, abandonment, personas. Treated as unmerged secondary research |
| `.cursor/skills/startup-financial-model/SKILL.md` | Present | Model method |
| `.cursor/skills/mobile-product-strategy/SKILL.md` | Present | Beachhead and kill-criteria discipline |
| `.cursor/skills/app-store-growth/SKILL.md` | Present | Store and acquisition constraints |

This brief does not rewrite those files.

### 2.2 Missing information

- `research/03-customer-research.md` is not yet on `main`. Customer findings below are provisional until that brief is merged and reviewed.
- No first-party retention, conversion, or price-test data exists. Every conversion, churn, and CAC figure in the scenarios is a hypothesis or a category benchmark.
- Google Play checkout prices were not visible on the public pages reviewed in the competitor brief. This brief does not invent Play prices.
- Structured, Tiimo, Any.do, and Fabulous list several App Store SKUs. The default paywall price is unknown unless an official web page states one price.
- No sourced Turkey willingness-to-pay survey was found.
- Founder salary, legal cost, and incorporation cost are unknown and are excluded.

### 2.3 Contradictions and assumptions that need validation

1. **RevenueCat plan mix conflicts on the same 2026 page.** One passage says Productivity is the monthly outlier at 77% of subscriptions and that Productivity draws 91% or 77% of revenue from monthly plans. A later passage says Productivity favors yearly plans at 77% of subscriptions sold. This model does not adopt either share. The 60% annual mix in the base case is a hypothesis.
2. **Two RevenueCat retention figures are easy to mix up.** Productivity yearly active renewal is 85.6%, and monthly active renewal is 28.2%. A separate year-1 retained-subscriber chart says Productivity yearly retention lags at 23%. Those are different metrics. LTV in this brief uses neither as a measured product result.
3. **Market SAM used a 2.5% paid-incidence assumption.** RevenueCat median D35 download-to-paid is 2.6% in North America and 2.0% in Western Europe. Those rates use downloads as the denominator. The scenario tables use monthly active users. The download rates are context for the conversion hypotheses.
4. **Market year-3 SOM of about USD 1–5 million is a share hypothesis.** At the base ARPPU in this model, USD 2.38 million ARR needs far more payers than 100,000 monthly active users can produce at 3% conversion.
5. **Competitor prices differ by channel.** Todoist web Pro is USD 7 monthly or USD 60 yearly. The US App Store listing shows USD 6.99 and USD 59.99. Any.do web Premium is USD 7.99 monthly or USD 4.99 per month billed annually. The US App Store listing shows Premium monthly SKUs at USD 9.99 and USD 5.99, and 12 months at USD 59.99.
6. **Turkey store prices are far below a straight USD conversion for several apps, and not for Todoist.** TickTick Turkey annual TRY 1,199.99 is about USD 23.32. Todoist Turkey annual TRY 1,999 is about USD 38.84. A single “Turkey discount” rule would misprice the test.
7. **Customer research did not lock a beachhead.** Market research hypothesized working adults and students. This brief chooses a narrower first audience and marks that choice as a decision based on payment evidence, still unvalidated by interviews.
8. **Any.do Turkey listing text still quotes USD subscription prices** while the in-app purchase list shows TRY amounts. The TRY amounts are used. The USD sentence is treated as stale listing text.

---

## 3. Methodology

1. Read the market brief, the competitor brief, and the unmerged customer brief.
2. Re-opened official pricing pages and App Store listings for the prices used in the recommendation. Competitor-brief prices were reused only where this pass confirmed them or where a new storefront was opened.
3. Collected Turkey App Store prices, which the competitor brief did not cover.
4. Took platform fees from Apple and Google pages opened on 2026-12-22.
5. Took subscription conversion, renewal, refund, and realized-value benchmarks from RevenueCat’s 2026 public report.
6. Took Apple Ads cost-per-install benchmarks from AppTweak’s 2026 benchmark page.
7. Built conservative, base, and optimistic scenarios from named drivers. Outputs are estimates.
8. Kept founder salary out of operating result, and stated that exclusion.

Limitations:

- Store prices are customer-facing listing prices. Tax treatment differs by country. The model treats list price as gross bookings before a separate tax adjustment, which overstates proceeds where the listed price includes VAT.
- AppTweak country CPI figures are all-category medians. The US Productivity CPI of USD 3.58 is category-specific. Turkey’s USD 1.02 CPI is an all-category country median.
- No architecture review was available. Infrastructure cost is a planning allowance anchored to Firebase’s published free quotas, not a measured bill.

---

## 4. Business model

### 4.1 Options

| Model | Fit | Evidence | Decision |
| --- | --- | --- | --- |
| Freemium | Strong | Free OS calendars and reminder apps are the default substitute. Customer research says users want a free tier that can run the core daily loop. RevenueCat freemium median D35 download-to-paid is 2.1%, versus 10.7% for hard paywalls, with nearly identical year-one retention | Use |
| Monthly subscription | Useful as a comparison | Easy to start. Productivity monthly active renewal is 28.2%, the weak point in RevenueCat’s category table | Offer, do not lead with it |
| Annual subscription | Strongest paid relationship | RevenueCat: yearly active renewal 83.4% overall; Productivity yearly 85.6%. Annual plans generate about 2x higher revenue per install than monthly plans in that report | Default offer |
| Lifetime purchase | Mixed | Structured lists lifetime SKUs, including USD 129.99 in the US and TRY 669.99 in Turkey. Some users prefer paying once. A lifetime sale prepays revenue and leaves sync, reminder, and support costs open-ended | Defer until retention and support cost are measured |
| One-time paid app | Weak for this job | Streaks is a paid download at USD 5.99, cited in the customer brief. A paid download fights free defaults and hides the product before the daily loop is proven | Reject for launch |
| Family plan | Later | Any.do web Family is USD 8.33 per month billed annually for 4 members, or USD 9.99 monthly. Customer research shows household sharing as a payment reason. Multi-user setup adds support cost | Defer until the individual loop retains |
| Individual / Pro / Premium tiers | Too early | Sunsama sells one Pro plan. Todoist sells Beginner, Pro, and Business. A new app with no usage data cannot price three tiers honestly | One Pro tier at launch |

### 4.2 Recommended model

**Freemium plus one Pro subscription, annual by default, monthly available, prices localized.**

Why:

- The job competes with free calendars and reminders. A hard paywall would cut the top of the funnel that product-led growth needs.
- Annual billing matches the only retention pattern in the category benchmarks that stays high.
- One tier keeps the first price test readable.
- Turkey needs a local price. Todoist’s own help page lists a localized Turkey Pro price of USD 5 monthly or USD 42 yearly, separate from its global USD 7 / USD 60.

Free tier should include the daily loop a person can trust: today’s timeline, a small number of habits, basic recurrence, and standard reminders. Customer research treats paywalled basics as an abandonment reason. Competitor research treats recurrence behind a paywall as a Structured weakness.

Pro should unlock the job people already pay other apps to finish: calendar connection on the day plan, unlimited habits and routines, stronger or repeated reminders, history and progress, and optional AI planning with a usage cap.

Conversion triggers to test, drawn from payment reasons in the customer brief and gates in the competitor brief:

- Calendar sync onto the day the person already lives in.
- Recurrence that matches real weeks, including selected weekdays.
- Reminder reliability for meetings, departure, and medication-like items.
- Progress history after the first week.
- Household sharing, later, and only after the individual product retains.

AI is a later paid feature. RevenueCat reports that AI apps earn more per payer and churn faster. That pattern does not prove AI will retain planner users.

---

## 5. Pricing comparison

Prices checked on 2026-12-22. App Store prices are listing snapshots. Where several SKUs share a name, every observed amount is listed. The current default checkout price is unknown in those cases.

### 5.1 Official web or help prices

| Product | Free | Paid price | Currency and period | Source |
| --- | --- | --- | --- | --- |
| Todoist Pro | Beginner, free | USD 7 monthly, or USD 5 per month billed yearly (USD 60). Global EUR 7 / 60 and GBP 7 / 60. Turkey localized USD 5 monthly or USD 42 yearly | Direct billing, help page updated 13 Nov 2026 | https://www.todoist.com/help/account-and-billing/plans/todoist-pro-pricing-update-in-2025-bxBvHZuJZ |
| TickTick Premium | Free, with caps including 5 habits | USD 49.99 per year on the upgrade page. Monthly web price not shown there | USD, annual | https://ticktick.com/upgrade |
| Any.do | Personal, free | Premium USD 7.99 monthly, or USD 4.99 per month billed annually. Family USD 9.99 monthly for 4, or USD 8.33 per month billed annually | USD, web page opened 2026-12-22 | https://www.any.do/pricing |
| Sunsama Pro | No free-forever plan; 14-day trial | USD 22 monthly, or USD 17 per month billed yearly | USD | https://www.sunsama.com/pricing |
| Structured Pro | Free timeline; Pro gates recurrence, calendar import, and AI | Help says price depends on region and does not publish one global price | Unknown as a single web price | https://help.structured.app/en/articles/324674 |

### 5.2 App Store listing prices

| Product | United States | United Kingdom | Germany | Turkey |
| --- | --- | --- | --- | --- |
| TickTick Premium | Monthly USD 4.99; annual USD 49.99. Confirmed in competitor brief, US listing | Monthly GBP 4.99; annual GBP 49.99 | Monthly EUR 4.99 and EUR 5.99; annual EUR 49.99 | Monthly TRY 129.99; annual TRY 1,199.99 |
| Todoist Pro | Monthly USD 6.99; yearly USD 59.99 | Monthly GBP 6.99; yearly GBP 59.99 | Monthly EUR 6.99; yearly EUR 59.99 | Monthly TRY 249.99; yearly TRY 1,999.00 |
| Structured Pro | Monthly USD 2.99 and USD 8.99; yearly USD 9.99 and USD 39.99; lifetime USD 129.99 | Monthly GBP 2.99 and GBP 5.99; yearly GBP 9.99 and GBP 17.99; lifetime GBP 59.99 | Monthly EUR 2.99 and EUR 4.99; yearly EUR 9.99 and EUR 19.99; lifetime EUR 69.99 | Monthly TRY 66.99 and TRY 69.99; yearly TRY 199.99 and TRY 249.99; lifetime TRY 669.99 |
| Routinery Premium | Monthly USD 5.00; yearly USD 36.00; 6 months USD 24.00 | UK prices recorded in the competitor brief: monthly GBP 3.49; yearly GBP 26.49 | Not re-opened in this pass | Monthly TRY 79.99; yearly TRY 579.99 and TRY 869.00; family yearly TRY 2,399.99 |
| Any.do Premium | Monthly USD 5.99 and USD 9.99; 12 months USD 59.99; promo SKUs also listed | Competitor brief: monthly GBP 8.99 and GBP 3.49; 12 months GBP 56.99 and GBP 21.49 | Not re-opened in this pass | Monthly TRY 31.99 and TRY 38.99; 12 months TRY 189.99, TRY 234.99, and TRY 399.99; promo SKUs also listed |
| Tiimo Pro | Listing shows several Pro SKUs from USD 7.00 to USD 54.00. Default price unknown | Several Pro SKUs from GBP 6.49 to GBP 39.99. Default unknown | Several Pro SKUs from EUR 6.00 to EUR 36.00. Default unknown | Several Pro SKUs from TRY 34.99 to TRY 879.99; lifetime TRY 4,399.00. Default unknown |

Store URLs are in the source list. USD equivalents below use the 22 December 2026 rates and are estimates.

| Observed Turkey annual price | TRY | USD equivalent |
| --- | --- | --- |
| Structured yearly SKU | 199.99 | 3.89 |
| Any.do 12-month high listed SKU | 399.99 | 7.77 |
| Routinery yearly | 579.99 | 11.27 |
| TickTick annual | 1,199.99 | 23.32 |
| Todoist yearly | 1,999.00 | 38.84 |

Turkey prices are localized. They are a uniform percentage of the US price. Todoist’s Turkey App Store yearly price stays close to its US yearly price in dollars. TickTick, Routinery, and Structured are much cheaper in Turkey than a straight conversion would imply.

### 5.3 Recommended test prices

| Market | Monthly test price | Annual test price | Annual USD equivalent | Position |
| --- | --- | --- | --- | --- |
| United States | USD 4.99 | USD 39.99 | 39.99 | Below TickTick and Todoist annual; aligned with Structured’s repeated USD 39.99 yearly SKU |
| United Kingdom | GBP 3.99 | GBP 29.99 | 38.34 | Below TickTick GBP 49.99; above Structured’s repeated GBP 17.99 |
| Germany / euro list | EUR 4.49 | EUR 34.99 | 37.40 | Below TickTick EUR 49.99; above Structured’s repeated EUR 19.99 |
| Turkey | TRY 79.99 | TRY 599.99 | 11.66 | Near Routinery Turkey; far below Todoist Turkey |

Europe in the user request is represented here by the UK and Germany storefronts. Other EU countries can start from the euro list and be checked in App Store Connect before launch. VAT-inclusive display prices should be confirmed in the store console. This brief did not open every EU storefront.

Annual discount versus paying monthly for 12 months, at the recommended US prices: 12 × 4.99 = 59.88; annual 39.99 is about 33% lower. Estimate.

### 5.4 Free-tier limits and premium triggers

Free, proposed for the test:

- Today timeline, including manually added items.
- Up to 5 active habits, matching TickTick’s free habit cap as a familiar ceiling. The number 5 is a test setting, not a measured optimum.
- Basic daily or weekly recurrence.
- One standard reminder per item.
- Local use and one-device history.

Pro triggers:

- Connect the existing calendar and keep it on the day timeline.
- Unlimited habits, routines, and custom weekday repeats.
- A second reminder or an alarm-style reminder for high-stakes items.
- Progress history beyond the current week.
- Optional AI day draft, capped.

The free tier has to complete a real day. Customer research records abandonment when reminders, recurrence, or sync sit entirely behind payment.

---

## 6. Financial model

### 6.1 Scope and definitions

- **Monthly active user (MAU):** a person who opens the app in the month. The six scales are snapshots, not a growth forecast.
- **Paying subscriber:** a MAU with an active paid plan in that month.
- **Conversion:** paying subscribers / MAU. RevenueCat’s download-to-paid rate uses a different denominator.
- **MRR:** paying subscribers × blended monthly revenue per payer, before store fees and refunds.
- **ARR:** MRR × 12. Annual plans are recognized monthly in this planning view. Cash from an annual plan arrives up front.
- **Gross margin:** (MRR − refunds − store fees − infrastructure − AI) / MRR.
- **Operating result:** gross profit − support − acquisition cost − tools and content. Founder salary is excluded.
- **Break-even:** the MAU at which operating result reaches zero under the stated cost rules.

### 6.2 Driver status

| Driver | Base value | Status |
| --- | --- | --- |
| US monthly price | USD 4.99 | Hypothesis, recommended test price |
| US annual price | USD 39.99 | Hypothesis, recommended test price |
| Annual share of payers | 60% | Hypothesis. RevenueCat plan-mix passages conflict |
| MAU-to-paid conversion | 3.0% | Hypothesis. Set near RevenueCat D35 download-to-paid of 2.6% in North America, which uses downloads as the denominator |
| Refund rate | 4.7% | Fact as a Productivity category median; applied here as a planning input |
| Store fee | 15% | Fact for Apple Small Business Program and for Google Play subscriptions in the markets modeled, while proceeds stay under the published thresholds |
| Monthly payer churn | 6% | Hypothesis. Used only for replacement-acquisition math |
| Install-to-paid | 2.5% | Hypothesis, set near RevenueCat North America D35 median |
| Paid share of replacement installs | 40% | Hypothesis |
| Blended CPI | USD 2.50 | Hypothesis, between AppTweak US Productivity CPI USD 3.58 and lower country medians |
| AI cost per payer | USD 0.012 | Estimate from a usage assumption and OpenAI’s published token prices |
| Infrastructure | USD 50 + USD 0.010 per MAU | Hypothesis, with Firebase free quotas as context |
| Support, tools, content | USD 550 fixed plus USD 0.15 per payer | Hypothesis |
| Founder salary | Excluded | Unknown |

### 6.3 Formulas

```text
payers = MAU × conversion
blended ARPPU = annual_share × (annual_price / 12) + (1 − annual_share) × monthly_price
MRR = payers × blended ARPPU
ARR = MRR × 12
refunds = MRR × refund_rate
store_fees = (MRR − refunds) × fee_rate
net_revenue = MRR − refunds − store_fees
infrastructure = 50 + infra_per_MAU × MAU
AI_cost = payers × AI_cost_per_payer
gross_profit = net_revenue − infrastructure − AI_cost
gross_margin = gross_profit / MRR
CAC = (paid_share × CPI) / install_to_paid
replacement_marketing = payers × monthly_churn × CAC
support = 100 + support_per_payer × payers
operating_result = gross_profit − support − replacement_marketing − 450
```

The USD 450 is tools USD 150 plus content USD 300. Both are assumptions.

Base blended ARPPU:

```text
0.60 × (39.99 / 12) + 0.40 × 4.99 = 3.9955 USD
```

Base net revenue per payer:

```text
3.9955 × (1 − 0.047) × (1 − 0.15) = 3.2366 USD
```

Base CAC:

```text
(0.40 × 2.50) / 0.025 = 40 USD per new payer
```

AI cost illustration, using OpenAI GPT-6 Luna Standard short-context prices of USD 0.10 per million input tokens and USD 0.50 per million output tokens:

```text
one plan request of 2,000 input + 800 output tokens
= 0.0002 + 0.0004 = USD 0.0006
20 requests per payer per month = USD 0.012
```

The token counts are assumptions. The unit prices are facts from https://platform.openai.com/docs/pricing, accessed 2026-12-22.

### 6.4 Scenario rules

| Driver | Conservative | Base | Optimistic |
| --- | --- | --- | --- |
| MAU-to-paid conversion | 1.5% | 3.0% | 5.0% |
| Annual share | 50% | 60% | 70% |
| Refund rate | 6.0% | 4.7% | 3.5% |
| Monthly payer churn | 10% | 6% | 4% |
| Install-to-paid | 1.5% | 2.5% | 4.0% |
| Paid share of replacement installs | 60% | 40% | 25% |
| CPI used | USD 3.58 | USD 2.50 | USD 2.00 |
| Resulting CAC | USD 143.20 | USD 40.00 | USD 12.50 |
| AI cost per payer | USD 0.020 | USD 0.012 | USD 0.008 |
| Infrastructure per MAU | USD 0.015 | USD 0.010 | USD 0.008 |
| Support per payer | USD 0.25 | USD 0.15 | USD 0.10 |
| Blended ARPPU | USD 4.16 | USD 4.00 | USD 3.83 |

Conservative ARPPU is higher than base ARPPU because the conservative mix has more monthly payers. Annual plans lower monthly recognized revenue and are still the better cash and retention offer. The scenarios change conversion, mix, refunds, churn, and acquisition together. They are not a one-variable sensitivity.

### 6.5 Base scenario

US prices. All figures Estimate.

| MAU | Conversion | Payers | MRR | ARR | Refunds | Store fees | Net revenue | Infra | AI | Gross margin | Support | Replacement marketing | Operating result, organic hold | Operating result, paid replacement |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1,000 | 3% | 30 | 120 | 1,438 | 6 | 17 | 97 | 60 | 0 | 30.6% | 105 | 72 | −518 | −590 |
| 5,000 | 3% | 150 | 599 | 7,192 | 28 | 86 | 485 | 100 | 2 | 64.0% | 123 | 360 | −189 | −549 |
| 10,000 | 3% | 300 | 1,199 | 14,384 | 56 | 171 | 971 | 150 | 4 | 68.2% | 145 | 720 | 222 | −498 |
| 25,000 | 3% | 750 | 2,997 | 35,960 | 141 | 428 | 2,427 | 300 | 9 | 70.7% | 213 | 1,800 | 1,456 | −344 |
| 50,000 | 3% | 1,500 | 5,993 | 71,919 | 282 | 857 | 4,855 | 550 | 18 | 71.5% | 325 | 3,600 | 3,512 | −88 |
| 100,000 | 3% | 3,000 | 11,987 | 143,838 | 563 | 1,713 | 9,710 | 1,050 | 36 | 71.9% | 550 | 7,200 | 7,624 | 424 |

Currency: USD per month, except ARR and gross margin. “Organic hold” keeps the USD 300 content budget and sets replacement ads to zero. “Paid replacement” adds the steady-state cost of replacing churned payers at the scenario CAC. Neither column includes founder salary.

### 6.6 Conservative scenario

| MAU | Payers | MRR | ARR | Store fees | Gross margin | Operating result, organic hold | Operating result, paid replacement |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 1,000 | 15 | 62 | 749 | 9 | −24.7% | −569 | −784 |
| 5,000 | 75 | 312 | 3,745 | 44 | 39.4% | −446 | −1,520 |
| 10,000 | 150 | 624 | 7,490 | 88 | 47.4% | −292 | −2,440 |
| 25,000 | 375 | 1,560 | 18,726 | 220 | 52.2% | 171 | −5,199 |
| 50,000 | 750 | 3,121 | 37,451 | 440 | 53.8% | 941 | −9,799 |
| 100,000 | 1,500 | 6,242 | 74,903 | 880 | 54.6% | 2,482 | −18,998 |

USD. Estimate. At 1,000 MAU, infrastructure exceeds net revenue, so gross margin is negative.

### 6.7 Optimistic scenario

| MAU | Payers | MRR | ARR | Store fees | Gross margin | Operating result, organic hold | Operating result, paid replacement |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 1,000 | 50 | 191 | 2,298 | 28 | 51.5% | −456 | −481 |
| 5,000 | 250 | 957 | 11,489 | 139 | 72.4% | 118 | −7 |
| 10,000 | 500 | 1,915 | 22,979 | 277 | 75.0% | 837 | 587 |
| 25,000 | 1,250 | 4,787 | 57,446 | 693 | 76.6% | 2,992 | 2,367 |
| 50,000 | 2,500 | 9,574 | 114,893 | 1,386 | 77.1% | 6,583 | 5,333 |
| 100,000 | 5,000 | 19,149 | 229,785 | 2,772 | 77.4% | 13,767 | 11,267 |

USD. Estimate. Optimistic ARPPU is slightly lower than base because more payers are on the annual plan.

### 6.8 Break-even

Break-even MAU = fixed monthly costs / contribution per MAU.

Fixed monthly costs in this model: infrastructure floor 50 + support floor 100 + tools 150 + content 300 = USD 600.

| Case | Break-even MAU, organic hold | Break-even MAU, paid replacement |
| --- | --- | --- |
| Conservative | about 19,500 | Not reached. Contribution after paid replacement is negative |
| Base | about 7,300 | about 58,600 |
| Optimistic | about 4,200 | about 5,100 |

Estimate. These points exclude founder salary. A founder drawing a salary would push break-even higher in direct proportion to that salary.

### 6.9 Turkey price sensitivity

Same base conversion, mix, refund, and fee assumptions. Prices TRY 79.99 monthly and TRY 599.99 annual, converted at 51.4670.

```text
blended ARPPU = 0.60 × (11.6578 / 12) + 0.40 × 1.5542 = USD 1.205
```

| MAU | Payers | MRR | ARR | Net revenue after refunds and 15% fee |
| --- | --- | --- | --- | --- |
| 10,000 | 300 | 361 | 4,336 | 293 |
| 100,000 | 3,000 | 3,614 | 43,364 | 2,927 |

USD. Estimate. A Turkey-only base at these prices produces about 30% of the US-price revenue. Turkey can support learning and local distribution. It does not carry the same revenue per payer.

A blended geography case, hypothesis mix of 40% US, 20% UK, 20% euro, 20% Turkey, gives blended ARPPU of about USD 3.39. At 10,000 MAU and 3% conversion, MRR is about USD 1,017 and ARR about USD 12,199. Estimate.

### 6.10 Platform fees used

- Apple Small Business Program: 15% commission for eligible developers at or under USD 1 million in proceeds. Fact. https://developer.apple.com/app-store/small-business-program/
- Apple standard auto-renewable subscriptions: 30% in the first year of paid service, then 15%, unless the Small Business Program rate applies. Fact. https://developer.apple.com/app-store/subscriptions/
- EU App Store terms effective 1 October 2026: 26% standard Apple in-app purchase commission; 15% for Small Business Program participants and for auto-renewable subscriptions after the first year. Fact. https://developer.apple.com/support/payment-options-on-the-app-store-in-the-eu/
- Google Play, users in the US, UK, and EEA: auto-renewing subscriptions 10% service fee plus 5% billing fee when Play Billing is used. Fact. https://support.google.com/googleplay/android-developer/answer/112622?hl=en
- Google Play, remaining markets including Turkey until a later rollout: 15% on subscriptions. Fact. Same page.

The model uses 15% in every scenario because the launch plan assumes Small Business Program enrollment and stays under the USD 1 million proceeds line at every scale in these tables. If the app is not enrolled, first-year Apple subscriptions outside the EU would cost 30%, and EU Apple in-app purchases would cost 26%. That sensitivity is material and should be rerun before launch.

### 6.11 What the model does not say

The tables do not show that 10,000 or 100,000 active users will arrive. They show the economics if those active-user levels exist. Reaching them is a distribution problem, and paid distribution is the expensive path.

---

## 7. Unit economics

### 7.1 Definitions

| Metric | Definition used here |
| --- | --- |
| CAC | Acquisition spend / new paying subscribers. Modeled as paid-share × CPI / install-to-paid |
| CPI | Ad spend / paid installs |
| ARPU | MRR / MAU |
| ARPPU | MRR / paying subscribers |
| Conversion | Paying subscribers / MAU, unless a source says download-to-paid |
| Churn | Share of paying subscribers lost in a month. Hypothesis in the scenarios |
| Retention | Share of subscribers still paid after a stated period. Source metric named when cited |
| LTV | Left unqualified as a single number. A simple planning ratio, net revenue per payer / monthly churn, is shown only as a sensitivity |
| Payback | CAC / net revenue per payer, in months |

### 7.2 Benchmarks

| Metric | Figure | Tag | Source |
| --- | --- | --- | --- |
| D35 download-to-paid, North America median | 2.6% | Fact, RevenueCat panel | https://www.revenuecat.com/state-of-subscription-apps |
| D35 download-to-paid, Western Europe median | 2.0% | Fact, RevenueCat panel | Same |
| Freemium vs hard paywall D35 | 2.1% vs 10.7% | Fact, RevenueCat panel | Same |
| Productivity year-1 realized LTV per payer | USD 24.95 | Fact, RevenueCat panel | Same |
| Productivity yearly active renewal | 85.6% | Fact, RevenueCat panel | Same |
| Productivity monthly active renewal | 28.2% | Fact, RevenueCat panel | Same |
| Overall monthly active renewal | 39.2% | Fact, RevenueCat panel | Same |
| Productivity median refund rate | 4.7% | Fact, RevenueCat panel | Same |
| Productivity year-1 retained subscribers, yearly plans | 23%, described as lagging | Fact, RevenueCat panel; different metric from active renewal | Same |
| US Apple Ads Productivity median CPI, 2025 | USD 3.58 | Fact, AppTweak estimate from its advertiser sample | https://www.apptweak.com/en/aso-blog/apple-ads-benchmarks |
| Apple Ads median CPI, all categories, US / UK / Germany / Turkey | USD 4.06 / 2.60 / 2.14 / 1.02 | Fact, AppTweak country table; not productivity-specific | Same |

### 7.3 Modeled unit economics

| Metric | Conservative | Base | Optimistic | Tag |
| --- | --- | --- | --- | --- |
| ARPPU | USD 4.16 | USD 4.00 | USD 3.83 | Estimate |
| ARPU at any MAU | USD 0.062 | USD 0.120 | USD 0.191 | Estimate. ARPU = conversion × ARPPU |
| Net revenue per payer per month | USD 3.32 | USD 3.24 | USD 3.14 | Estimate |
| CAC | USD 143 | USD 40 | USD 12.50 | Estimate from hypothesized funnel |
| Payback | 43 months | 12.4 months | 4.0 months | Estimate |
| Simple LTV, net monthly / churn | USD 33 | USD 54 | USD 79 | Estimate, and only if the churn hypothesis holds |
| LTV / CAC on that simple LTV | 0.23 | 1.35 | 6.28 | Estimate |

A healthy subscription business is usually described as recovering CAC inside 12 months and keeping LTV at several times CAC. On the category benchmark, year-1 realized value of USD 24.95 does not cover a USD 40 base CAC. Fully paid US acquisition at the AppTweak Productivity CPI is worse:

```text
USD 3.58 / 0.026 = USD 138 CAC per payer
```

Estimate, assuming every install is paid and download-to-paid equals 2.6%.

### 7.4 Metrics that matter at launch

In order:

1. **Day-7 and day-30 retention of the free daily loop.** Payment cannot rescue a product people stop opening. The customer brief cites a JMIR 2024 finding, for lifestyle and mental-health apps, of about 70% abandonment within 100 days. That study is adjacent evidence, not a planner census.
2. **Activation:** share of new users who place tomorrow’s items on a timeline on day 0 or day 1. RevenueCat reports 71.9% of Productivity conversions occur on day 0.
3. **Free-to-paid conversion after the user has felt the paid trigger.** Measure it on MAU and on downloads, separately.
4. **First renewal rate,** especially on the annual plan.
5. **Refund rate.** Productivity’s 4.7% median is the comparison line.
6. **CAC only after organic conversion is known.** Buying installs before retention is measured spends against an unknown LTV.

Launch thresholds, hypotheses for a go / no-go review after the first cohorts:

| Signal | Concerning | Worth continuing | Healthy enough to spend more |
| --- | --- | --- | --- |
| Day-30 free retention | below 15% | 15–25% | above 25% |
| MAU-to-paid conversion | below 1.5% | 1.5–3% | above 3% |
| Annual first renewal | below 50% | 50–70% | above 70% |
| Refund rate | above 8% | 4–8% | at or below 4.7% |
| Paid CAC payback | above 12 months | 6–12 months | under 6 months |

These thresholds are planning rules. They are industry standards published for this product.

---

## 8. Go-to-market

### 8.1 Turkey-first versus global-first

Turkey has lower observed Apple Ads CPI in AppTweak’s all-category country table, USD 1.02 versus USD 4.06 in the United States. Turkey also has much lower recommended revenue per payer, and inflation near 30% in the market brief. A Turkey-only launch teaches localization and reminder reliability. It under-tests the price the business needs.

Recommendation: ship English and Turkish, soft-launch in Turkey for product reliability, and run the first price test in the United States. Add the UK and Germany after the US paywall and annual renewal can be read. Global-first paid acquisition, before retention is known, is the path the unit economics do not support.

### 8.2 Channel roles

| Channel | Role at launch | Constraint |
| --- | --- | --- |
| App Store Optimization | Primary discovery | AppTweak says around 65% of App Store downloads happen after a search. Listing must show the day timeline, habits, and calendar together |
| Product-led growth | Primary conversion | Free daily loop, then a paywall at calendar, unlimited routines, or stronger reminders |
| Content marketing | Organic demand | Planning, habit, and student-schedule searches. Slow, and the right early channel |
| TikTok, Instagram, YouTube | Creative tests | Show one morning planned in the app. Do not buy broad awareness before retention |
| Reddit | Listening and careful participation | Customer research already uses Reddit as language evidence. Promotional posting is a poor fit |
| Referral | After retention | A referral reward should unlock Pro time, not cash, until fraud and cost are known |
| Influencer and creator partnerships | Small tests with ADHD, study, and training creators | Pay for a tracked link or code. Do not prepay large packages |
| Paid acquisition | Capped learning budget | US Productivity CPI around USD 3.58 makes paid scale unattractive until conversion and renewal beat the base case |

Store policy: no incentivized ratings, no misleading screenshots, no keyword stuffing. Those constraints come from the app-store growth skill and remain in force.

### 8.3 First 90 days

Days 1–30:

- Publish iOS and Android listings in English and Turkish.
- Free tier runs the daily loop. Pro paywall offers annual first, monthly second.
- Instrument activation, day-7 retention, reminder delivery, paywall view, trial or purchase, refund, and cancel reason.
- Recruit the first users from personal networks, student and productivity communities, and store search. No broad paid campaign.

Days 31–60:

- Interview or survey the retained users and the users who churned. The unmerged customer brief is not a substitute for this.
- Test the US annual price at USD 39.99 against one nearby annual price, such as USD 34.99 or USD 44.99. Change one price at a time.
- Fix reminder failures before adding AI.
- Start a small Apple Ads search campaign in the US only if day-30 retention is at least in the “worth continuing” band.

Days 61–90:

- Read first renewals on monthly plans. Annual renewals will not yet be visible.
- Decide whether Turkey price TRY 599.99 converts, or whether the free tier is the Turkey product for now.
- Keep or kill paid spend using payback, not install volume.
- Do not add a family plan, lifetime SKU, or second paid tier in these 90 days.

### 8.4 Twelve-month growth strategy

- Months 1–3: reliability, activation, and the US price test.
- Months 4–6: UK and Germany listings at the euro and sterling test prices. Content in English, Turkish, and German. Creator tests with tracked codes.
- Months 7–9: referral loop if day-30 retention holds. Household sharing only if individual retention is already healthy.
- Months 10–12: paid acquisition only in markets where observed CAC payback is inside 12 months. Revisit AI only if capped usage improves retention rather than refunds.

Kill or pause criteria:

- Day-30 free retention stays below 15% after two onboarding revisions.
- MAU-to-paid conversion stays below 1.5% at the test price.
- Refund rate stays above 8%.
- Paid cohorts do not repay CAC inside 12 months and organic growth is flat.

---

## 9. Business risks

| Risk | Why it is material | What the model does |
| --- | --- | --- |
| Strong free competitors | Google Calendar, Apple Reminders, and free tiers of TickTick, Todoist, and Structured already cover pieces of the job | Free tier must complete a day. Paid value has to be the combined loop |
| Subscription fatigue | Customer research records users who refuse another subscription and prefer one-time prices. A German TickTick review on the opened store page objects to yearly subscriptions | Annual plan is cheaper than 12 monthly payments. Lifetime stays deferred, not ignored |
| High churn | Productivity monthly active renewal is 28.2%. Habit products lose people after the first weeks | Model uses annual as the default. Monthly churn remains the weak case |
| High acquisition costs | US Productivity Apple Ads CPI median USD 3.58. Implied paid CAC can exceed year-1 payer value | Launch plan caps paid spend |
| Low willingness to pay | No direct survey. Store prices show a personal band well below Sunsama and Motion | Test price sits inside the personal band |
| Feature commoditization | “All-in-one” and AI planning are already competitor claims | Differentiation is the combined day, not the slogan |
| AI costs | Token prices are low per request at the assumed volume, and uncapped use or a larger model changes the bill. EU or private processing can add a published surcharge | AI is optional, paid, and capped. Base AI cost is USD 0.012 per payer per month |
| Platform dependency | Discovery, billing, refunds, and fees sit with Apple and Google. Reminder reliability also depends on OS notification permission | Model includes store fees. Product risk is reminder failure, which customer research already records |
| Turkey purchasing power | Local prices cut revenue per payer. Inflation raises the chance of price resets | Turkey is a localized test, not the revenue base case |
| Store-fee enrollment | Without Small Business Program enrollment, Apple’s first-year commission is 30%, or 26% in the EU | Model assumes 15%. Rerun if enrollment fails |

---

## 10. Final recommendation

**Is this commercially attractive?**  
Conditionally. A lean freemium subscription can cover its modeled cash costs once a few thousand retained users pay, if acquisition stays mostly organic and founder salary is outside the early model. It is not attractive as a paid-growth consumer app at current US productivity install costs. At 100,000 monthly active users, base ARR is about USD 144,000 before salary. That is a small software business, and a venture-scale outcome only if conversion, retention, and distribution all beat this base case.

**Primary target audience.**  
Adults who already use a phone calendar and still keep habits, chores, work tasks, or training somewhere else. Students are part of that audience when deadlines and routines collide. Household coordinators and sports parents are later audiences, because sharing and schedule import add cost before the individual loop is proven.

**First paid feature.**  
Calendar on the day timeline, together with unlimited recurring habits and routines. Stronger reminders are the close second. AI planning is not the first paid feature.

**Price to test first.**  
United States annual Pro at USD 39.99, with USD 4.99 monthly as the comparison. Then Turkey at TRY 599.99 annual, the UK at GBP 29.99 annual, and the euro list at EUR 34.99 annual.

**What must be validated before investing heavily.**

1. Day-30 retention of the free daily loop.
2. Reminder delivery on iOS and Android.
3. MAU-to-paid conversion at the test price.
4. Annual-plan uptake and first renewal.
5. Refund and cancel reasons.
6. Whether Turkey converts at the local price or mainly uses the free tier.
7. Observed CAC and payback on a small paid test.
8. Actual infrastructure and support cost per active user.
9. Whether AI improves week-4 retention enough to justify its cost and privacy load.

Until those are measured, the right spend is product reliability and a small price test. A large acquisition budget is not supported by this model.

---

## 11. Open questions and assumptions

1. What share of monthly active users will pay USD 39.99 per year?
2. Will users choose annual or monthly? RevenueCat’s public page conflicts on Productivity plan mix.
3. What is the default Structured, Tiimo, and Fabulous checkout price in each storefront? Listings show several SKUs.
4. What are Google Play prices in Turkey, the US, the UK, and Germany?
5. Does Small Business Program enrollment succeed before the first paid user?
6. What founder salary, if any, must the business cover in year 1?
7. How many reminder or sync failures appear in the first 1,000 users?
8. Does calendar connection increase conversion more than unlimited habits?
9. What AI usage cap keeps cost and privacy acceptable?
10. Can the unmerged customer brief be reconciled with this beachhead after review?

Assumptions that move the result most: conversion, organic share of acquisition, annual renewal, and whether the US price or the Turkey price dominates the payer mix.

---

## 12. Sources

Access date for every source below: 2026-12-22.

1. Market analysis, `research/01-market-analysis.md`, prepared 2026-12-22.
2. Competitor analysis, `research/02-competitor-analysis.md`, access date 2026-12-22.
3. Customer discovery draft, `research/03-customer-research.md`, branch `cursor/customer-discovery-research-6df5`, prepared 2026-12-22. Not on `main` when this brief was written.
4. Todoist pricing help, Pro price update, page updated 13 Nov 2026. https://www.todoist.com/help/account-and-billing/plans/todoist-pro-pricing-update-in-2025-bxBvHZuJZ
5. TickTick upgrade page. https://ticktick.com/upgrade
6. Any.do pricing. https://www.any.do/pricing
7. Sunsama pricing. https://www.sunsama.com/pricing
8. Structured Pro help, edited 26 Oct 2026. https://help.structured.app/en/articles/324674
9. TickTick App Store US, UK, Germany, Turkey: https://apps.apple.com/us/app/ticktick-to-do-list-calendar/id626144601 ; https://apps.apple.com/gb/app/ticktick-to-do-list-calendar/id626144601 ; https://apps.apple.com/de/app/ticktick-to-do-list-calendar/id626144601 ; https://apps.apple.com/tr/app/ticktick-to-do-list-calendar/id626144601
10. Todoist App Store US, UK, Germany, Turkey: https://apps.apple.com/us/app/todoist-to-do-list-calendar/id572688855 ; https://apps.apple.com/gb/app/todoist-to-do-list-calendar/id572688855 ; https://apps.apple.com/de/app/todoist-to-do-list-calendar/id572688855 ; https://apps.apple.com/tr/app/todoist-to-do-list-calendar/id572688855
11. Structured App Store US, UK, Germany, Turkey: https://apps.apple.com/us/app/structured-daily-planner-todo/id1499198946 ; https://apps.apple.com/gb/app/structured-daily-planner-todo/id1499198946 ; https://apps.apple.com/de/app/structured-daily-planner-todo/id1499198946 ; https://apps.apple.com/tr/app/structured-daily-planner-todo/id1499198946
12. Routinery App Store US and Turkey: https://apps.apple.com/us/app/routinery-habit-routine-planner/id1450486923 ; https://apps.apple.com/tr/app/routinery-habit-routine-planner/id1450486923
13. Any.do App Store US and Turkey: https://apps.apple.com/us/app/any-do-to-do-list-calendar/id497328576 ; https://apps.apple.com/tr/app/any-do-to-do-list-calendar/id497328576
14. Tiimo App Store US, UK, Germany, Turkey: https://apps.apple.com/us/app/tiimo-to-do-list-planner/id1480220328 ; https://apps.apple.com/gb/app/tiimo-to-do-list-planner/id1480220328 ; https://apps.apple.com/de/app/tiimo-to-do-list-planner/id1480220328 ; https://apps.apple.com/tr/app/tiimo-to-do-list-planner/id1480220328
15. RevenueCat, State of Subscription Apps 2026. https://www.revenuecat.com/state-of-subscription-apps
16. Apple Small Business Program. https://developer.apple.com/app-store/small-business-program/
17. Apple auto-renewable subscriptions. https://developer.apple.com/app-store/subscriptions/
18. Apple EU payment options, terms effective 1 Oct 2026. https://developer.apple.com/support/payment-options-on-the-app-store-in-the-eu/
19. Google Play service fees. https://support.google.com/googleplay/android-developer/answer/112622?hl=en
20. AppTweak Apple Ads benchmarks 2026, published 19 Aug 2026. https://www.apptweak.com/en/aso-blog/apple-ads-benchmarks
21. OpenAI API pricing. https://platform.openai.com/docs/pricing
22. Firebase pricing. https://firebase.google.com/pricing
23. TCMB exchange-rate bulletin, 22 Dec 2026. https://www.tcmb.gov.tr/kurlar/today.xml
24. ECB euro reference rates, 22 Dec 2026. https://www.ecb.europa.eu/stats/policy_and_exchange_rates/euro_reference_exchange_rates/html/index.en.html

---

## 13. Claim log

| ID | Claim | Tag | Source |
| --- | --- | --- | --- |
| F1 | Todoist Pro direct price is USD 7 monthly or USD 60 yearly, with Turkey localized at USD 5 or USD 42 | Fact | S4 |
| F2 | TickTick Premium is USD 49.99 per year on the upgrade page | Fact | S5 |
| F3 | TickTick Turkey App Store shows TRY 129.99 monthly and TRY 1,199.99 annual | Fact | S9 |
| F4 | Todoist Turkey App Store shows TRY 249.99 monthly and TRY 1,999 yearly | Fact | S10 |
| F5 | Structured listings show multiple Pro SKUs; help says price varies by region | Fact | S8, S11 |
| F6 | Any.do web Premium is USD 7.99 monthly or USD 4.99 per month billed annually | Fact | S6 |
| F7 | Apple Small Business Program commission is 15% | Fact | S16 |
| F8 | Google Play subscriptions are 10% + 5% in the US, UK, and EEA, and 15% in remaining markets including Turkey | Fact | S19 |
| F9 | RevenueCat Productivity year-1 realized LTV per payer is USD 24.95 | Fact, panel | S15 |
| F10 | RevenueCat Productivity yearly active renewal is 85.6% and monthly active renewal is 28.2% | Fact, panel | S15 |
| F11 | RevenueCat Productivity median refund rate is 4.7% | Fact, panel | S15 |
| F12 | AppTweak US Productivity median Apple Ads CPI is USD 3.58 | Fact, vendor benchmark | S20 |
| F13 | TCMB USD selling rate on 22 Dec 2026 is 51.4670 | Fact | S23 |
| E1 | Recommended US test price USD 4.99 / USD 39.99 | Hypothesis | Section 5.3 |
| E2 | Base blended ARPPU is USD 3.9955 | Estimate | Section 6.3 |
| E3 | Base CAC is USD 40 | Estimate | Section 6.3 |
| E4 | Base ARR at 100,000 MAU is USD 143,838 | Estimate | Section 6.5 |
| E5 | Base organic-hold break-even is about 7,300 MAU, excluding salary | Estimate | Section 6.8 |
| E6 | Turkey recommended annual price TRY 599.99 is about USD 11.66 | Estimate | Section 5.3 |
| H1 | 3% of MAU will pay in the base case | Hypothesis | Section 6.2 |
| H2 | Organic acquisition can hold the base without paid replacement | Hypothesis | Section 8 |
| H3 | The combined day loop is the first paid feature users will buy | Hypothesis | Section 10 |
| H4 | The business is attractive only with lean costs and mostly organic growth | Hypothesis, based on E3–E5 and F9 | Section 10 |

---

## 14. Quality check

- Currency, horizon, and case definitions are explicit.
- Material drivers are sourced, assumed, or marked unknown.
- Revenue, fee, CAC, payback, and break-even formulas are shown.
- LTV is qualified because product retention is unknown.
- Platform fees and refunds are included.
- Scenarios change named drivers.
- Outputs are tagged as estimates.
- No traction, retention, or market share was invented.
- Other research files were not modified.
- No application code was written.
