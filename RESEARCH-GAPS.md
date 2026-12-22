# Research gaps and quality assessment

Prepared: 2026-12-22  
Access date for verification sources in this file: 2026-12-22  
Scope: final synthesis of the DailyPlanner research set. Existing files under `research/` were read and left unchanged.

Claim tags used here and in the other final documents:

- **Verified fact:** observed on an official or primary page opened for this synthesis, or already cited with a dated source and rechecked where the decision depends on it.
- **Evidence-based interpretation:** a conclusion drawn from cited evidence. It is stronger than a guess and weaker than a measured product result.
- **Assumption:** a planning input that current evidence does not establish.
- **Unknown / needs validation:** missing, conflicted, or not measurable from the available research.

## 1. What was reviewed

| File | Status on 2026-12-22 | Role |
| --- | --- | --- |
| `research/00-research-execution-plan.md` | Present | Original plan. Status line still says research had not started. |
| `research/01-market-analysis.md` | Present | Market boundary, demand, TAM/SAM/SOM |
| `research/02-competitor-analysis.md` | Present | Named competitors, prices, gaps |
| `research/03-customer-research.md` | Present | Public reviews, Reddit, abandonment studies. No interviews |
| `research/04-financial-model.md` | Present | Pricing and scenario model |
| `research/05-technical-feasibility.md` | Present | Framework, notifications, backend |
| `research/06-ux-product-design.md` | Present | Navigation, Today, creation, reminders |
| `.cursor/skills/*` | Present, seven skills | Method standards used by the earlier phases |

### Missing files

The user request asked for `research/01-market-analysis.md` through `research/06-ux-product-design.md`. Those six files are present.

The original execution plan named a different document set that was never written:

| Planned file | Status |
| --- | --- |
| `research/01-research-brief.md` | Missing. The later phase files used the product description from the research requests instead. |
| `research/07-app-store-growth.md` | Missing. Store-growth planning was not completed as its own phase. |
| `research/08-product-strategy.md` | Missing. Product strategy is completed in this final synthesis, not in an earlier file. |
| `research/09-source-log.md` | Missing. Sources live inside each phase file. |
| `research/10-consolidation-review.md` | Missing. This file and the other final documents perform that review. |
| `research/drafts/` | Not present. |

No first-party interviews, diary studies, prototype tests, App Store Connect data, Play Console data, or paid app-intelligence seat were available. Those absences are stated in the phase files and remain open.

## 2. Research-quality assessment

The six phase files are usable. They date sources, separate facts from estimates, and refuse several unsupported market claims. They are not sufficient, by themselves, for an unconditional build decision.

| Area | Quality | What holds | What does not |
| --- | --- | --- | --- |
| Market sizing | Medium | Conflicting publisher ranges are shown side by side. Enterprise productivity figures are kept out of TAM. | Paid incidence, Turkey planner spend, and year-3 share are assumptions. Syndicated TAM pages were not re-opened in this synthesis. |
| Competitor pricing | High for the prices rechecked today | TickTick, Todoist, Any.do, Sunsama, and several App Store listings were reopened on 2026-12-22. | Google Play checkout prices remain unknown. Structured, Tiimo, and Fabulous still show multiple SKUs. Default checkout price is unknown where several SKUs share a name. |
| Customer evidence | Medium as language evidence, low as demand proof | Repeated complaints about forgetting, noisy reminders, setup cost, split tools, and paywalls are documented with URLs. | No interviews. Reddit samples are small. Several threads were started by people building apps. Personas are sketches. |
| Financial model | Medium | Formulas, fee sources, and the SOM mismatch are explicit. | Conversion, annual mix, CAC, and founder salary are assumptions. The earlier model paywalled calendar read, which conflicts with parity evidence. |
| Technical feasibility | High on platform limits that were rechecked | Local notifications, AlarmKit, Android exact alarms, reboot cancellation, and repeating-alarm inexactness match official docs opened today. | iOS pending-notification count and iOS reboot survival remain unconfirmed on current API pages. No device spike has been run. |
| UX design | Medium as a design hypothesis | Recommendations follow the cited complaints and competitor gaps. | No prototype was tested. Layout, permission timing, and weekly-count progress are untested. |

Overall: the research is good enough to reject an undifferentiated all-in-one launch and good enough to define a narrow validation plan. It is not good enough to treat retention, willingness to pay, or switching as known.

## 3. Outdated or time-sensitive information

| Item | Why it is time-sensitive | Treatment |
| --- | --- | --- |
| Store prices, ratings, and SKU lists | Captured 2026-12-22. Listings change. | Rechecked for the prices this decision uses. Treat as dated snapshots. |
| Google Play service fees | Page opened 2026-12-22 describes a 30 June 2026 rollout for US, UK, and EEA, and a later rollout for other markets. | Use the page as current. Recheck before launch. |
| Turkey CPI | TCMB table shows November 2026 annual CPI at 30.08%. December 2026 was not yet on the opened table. | Use November 2026. Do not treat it as a December print. |
| RevenueCat State of Subscription Apps 2026 | Public page opened 2026-12-22. Panel, not this product. | Use as category context only. |
| Flutter supported platforms | Docs say Flutter 3.50, page updated 2026-11-11. | Current as of that page. Recheck at implementation time. |
| Structured help on habit tracking | Help edited 2026-09-25, reopened 2026-12-22. | Still says Structured has no habit tracking, streaks, or completion percentages. |
| Customer quotes from 2017–2024 | Some store reviews are old. | Use recent threads and 2026 reviews first. Old quotes are language evidence only. |
| Business of Apps subscription total from 2023 | Market file already flags this as older than 24 months. | Do not use for sizing. |

## 4. Unsupported or weakly supported market-size claims

| Claim | Classification | Why |
| --- | --- | --- |
| Global personal daily / digital planner TAM of USD 0.74–3.51 billion in 2025 | Evidence-based interpretation of published estimates | The range comes from syndicated pages with undisclosed methods. This synthesis did not re-open those paywalled or marketing pages. Use the range only as a planning bound. |
| Habit-tracking apps at USD 1.2–1.94 billion in 2025 | Evidence-based interpretation of published estimates | Same limit. Overlaps planner spend. Do not add the two ranges. |
| Productivity apps at about USD 12–13 billion | Published estimate, adjacent only | Market file records that Mordor’s definition is mostly business software and desktop. It is not this product’s TAM. |
| Base SAM of USD 477 million | Assumption | Formula is explicit: 763.0 million internet users × 2.5% paid incidence × USD 25. Incidence was not observed. |
| Year-3 SOM of about USD 1–5 million | Assumption, and inconsistent with the later revenue model | At the recommended US price and 2.5% of MAU paying, USD 2.38 million ARR needs about 49,600 payers, or about 2.0 million MAU. The market file’s SOM is a share hypothesis, not a reachable plan. |
| Turkey 2025 app spend of USD 1.35 billion | Secondary report | Market file already says the Sensor Tower Turkey page confirmed top-15 status and 35% growth without restating the dollar total on the fetched page. |
| “65% of US adults track routines” and a USD 13 billion habit market | Unsupported | Market file excluded these. They stay excluded. |
| Vendor user counts, including Structured “1.5 million active users” and Todoist “50 million+” | Vendor claim | Not market size. |

## 5. Assumptions previously presented close to facts

| Statement | Classification | Correction |
| --- | --- | --- |
| A new entrant has a genuine opportunity | Evidence-based interpretation | True only for a narrow paid niche. False for broad paid adoption of an undifferentiated all-in-one app. The market file itself says this. |
| Working adults and students are the beachhead | Assumption | Market file labeled this a hypothesis. Customer research left the beachhead open. |
| 3% of monthly active users will pay | Assumption | The earlier financial model set this near RevenueCat’s 2.6% North America day-35 download-to-paid median. Downloads and MAU are different denominators. This synthesis uses 2.5% of MAU as the base hypothesis and does not treat it as measured. |
| 60% of payers will choose annual | Assumption | RevenueCat’s 2026 page conflicts with itself on Productivity plan mix. See section 6. |
| Calendar connection should be the first paid feature | Assumption, and a weak one | Customer research records sync and calendar connection as payment reasons. Competitor research also treats calendar import as parity. Paywalling the first calendar read would make the day incomplete. |
| AI daily planning will improve retention | Unknown / needs validation | RevenueCat reports AI apps earn more per payer and churn faster. That does not prove planner retention. |
| Turkey-first launch | Assumption | Turkey has reach, inflation near 30%, and much lower observed local prices. It is a localization and reliability market, not the revenue base. |
| Flutter is the right framework for this founder | Evidence-based interpretation | Founder skill is .NET and PostgreSQL. Flutter is still the better client for a custom timeline and one codebase, with a native alarm bridge. This is a recommendation, not a measured productivity result. |

## 6. Conflicting conclusions between phases

| Conflict | Sources | Resolution used in this synthesis |
| --- | --- | --- |
| All-in-one demand versus combo-app rejection | Customer research records both “I want one app” and “combo apps compromise one side.” Competitor research says “all-in-one” is already a marketing claim. Market research says an undifferentiated all-in-one has no genuine opportunity. | Do not position as all-in-one. Position as a typed personal day: habits, tasks, chores, sessions, and calendar events with different completion rules. |
| Beachhead | Market: working adults and students. Customer: routine-fragile adults and household operators show clearer daily pain; calendar workers have stronger paid tools. Financial and UX: adults who already keep a phone calendar and still split habits, chores, or training. | First customer: a calendar-using adult whose habits, chores, or training currently live in a second app. Students are included only when they already have that split. Household sharing and sports parents wait. |
| Free-tier boundary | UX and customer research: recurrence and reminders must work on free. Financial model: free caps habits at 5 and puts calendar connection on Pro. Competitor research: Structured’s paid recurrence is a complaint; calendar import is parity. | Free must run the daily loop, including recurrence, one reminder, and read-only calendar events. Pro sells sync, history, extra reminders, alarm mode, and later AI. |
| Alarm-grade reminders in MVP | Competitor research treats alarm reliability as a bar. UX keeps true alarms later until architecture confirms them. Technical research allows AlarmKit on iOS 26+ and exact alarms on Android, with restrictions. | MVP ships reliable local notifications and an honest Important mode. Alarm-grade mode ships only after a device spike. The product must not promise Clock-app behavior. |
| Turkey versus United States first | Market: monetize US, UK, Germany; use Turkey for reach. Financial: soft-launch Turkey, price-test the US. UX: English and Turkish. | Build English and Turkish. Use Turkey for reliability and language. Run the first paid price test where revenue per payer can support the business, starting with the United States storefront. |
| Year-3 revenue | Market SOM about USD 1–5 million. Earlier financial model: about USD 144,000 ARR at 100,000 MAU in its base case. | Use the financial model’s scale, then make it more conservative. The market SOM is not a planning target for year 3. |
| Infrastructure cost | Financial model: USD 50 + USD 0.010 per MAU. Technical model: Supabase Pro at USD 25/month through 100,000 MAU, with compute step-up unknown. | Use USD 25 plus a small per-MAU allowance. The earlier infrastructure line was a planning allowance, not a measured bill. |
| AI cost | Financial model: USD 0.012 per payer per month. Technical model: a smaller token assumption and a different user share. | Both are estimates. AI stays out of MVP. Later AI is capped. Token prices were rechecked; usage volume was not. |
| RevenueCat Productivity plan mix | Same 2026 page, opened 2026-12-22, says Productivity is the monthly outlier at 77% and also says Productivity favors yearly at 77%. | Do not adopt either share. Annual remains the default offer because yearly renewal is higher, not because the mix is known. |
| RevenueCat Productivity retention | Yearly active renewal 85.6%. Monthly active renewal 28.2%. A separate yearly retained-subscriber figure of 23% appears in the same report. Customer research cited the 23% figure. | These are different metrics. Active renewal is not the same as share of subscriptions still paid after one year. Neither is this product’s retention. |
| Any.do recurring tasks | Pricing page lists recurring tasks under Premium. Competitor research says help text allows basic recurrence on free. | Treat Any.do’s public pages as internally inconsistent. Do not use Any.do as proof that recurrence must be paid. |
| Routinery calendar sync | Competitor research: App Store FAQ says no direct calendar sync; release notes and a December 2026 blog say calendar connection exists. | Leave conflicted. No hands-on trial was available. |

## 7. Competitor prices rechecked on 2026-12-22

| Product | What was reopened | Result | Classification |
| --- | --- | --- | --- |
| TickTick | https://ticktick.com/upgrade | Premium US$49.99/year. Free habit count 5. Premium habit count 299. Free reminders 2 per task. | Verified fact |
| TickTick US App Store | https://apps.apple.com/us/app/ticktick-to-do-list-calendar/id626144601 | Annual $49.99, monthly $4.99. Rating 4.9. | Verified fact |
| TickTick Turkey App Store | https://apps.apple.com/tr/app/ticktick-to-do-list-calendar/id626144601 | Annual ₺1.199,99, monthly ₺129,99. | Verified fact |
| Todoist | https://www.todoist.com/pricing | Pro US$5/month billed yearly (US$60) or US$7 monthly. Recurring tasks and task reminders on Beginner. Calendar layout, duration, and custom reminders on Pro. | Verified fact |
| Todoist US App Store | https://apps.apple.com/us/app/todoist-to-do-list-calendar/id572688855 | Pro yearly $59.99, monthly $6.99. Rating 4.8. | Verified fact |
| Todoist Turkey App Store | https://apps.apple.com/tr/app/todoist-to-do-list-calendar/id572688855 | Pro yearly ₺1.999,00, monthly ₺249,99. | Verified fact |
| Todoist Turkey localized direct price | https://www.todoist.com/help/account-and-billing/plans/todoist-pro-pricing-update-in-2025-bxBvHZuJZ | Help page lists Turkey localized Pro at USD 5 monthly or USD 42 yearly. Search extract opened 2026-12-22; full pricing page fetch timed out once, then succeeded. | Verified fact from the help page extract |
| Any.do | https://www.any.do/pricing | Premium $4.99/month billed annually or $7.99 monthly. Family $8.33/month for 4 billed annually, or $9.99 monthly. | Verified fact |
| Sunsama | https://www.sunsama.com/pricing | $17/month billed yearly, $22 monthly. 14-day trial, no card. No free-forever plan. | Verified fact |
| Structured | https://help.structured.app/en/articles/324674 and US App Store listing | Pro gates recurring tasks, calendar import, and AI. Price depends on region. US listing shows yearly $39.99 and $9.99, monthly $2.99 and $8.99, lifetime $129.99. Default checkout price unknown. | Verified fact for gates and listed SKUs. Default price unknown. |
| Structured habits | https://help.structured.app/en/articles/10668482 | No analytics, habit tracking, streaks, or completion percentages. | Verified fact |

Not rechecked in this synthesis: Google Play checkout prices, Fabulous current default price, HabitNow checkout price, Motion individual web price, UK and Germany storefronts beyond the earlier competitor file.

## 8. Technical claims rechecked on 2026-12-22

| Claim | Source | Classification |
| --- | --- | --- |
| A local notification is delivered by the system at the scheduled time, including when the app is not running. A repeating calendar trigger is rescheduled after delivery. | https://developer.apple.com/documentation/usernotifications/scheduling-a-notification-locally-from-your-app | Verified fact |
| AlarmKit alarms override Focus and silent mode, require authorization, and are available on iOS 26.0+. | https://developer.apple.com/documentation/alarmkit/scheduling-an-alarm-with-alarmkit and https://developer.apple.com/videos/play/wwdc2025/230/ | Verified fact |
| Time Sensitive notifications can break through Focus if the user allows it. The user can turn that off. | https://developer.apple.com/documentation/usernotifications/unnotificationinterruptionlevel/timesensitive | Verified fact |
| On Android 4.4+, repeating alarms are inexact. Alarms are canceled on shutdown and must be rescheduled after boot. | https://developer.android.com/develop/background-work/services/alarms | Verified fact |
| `SCHEDULE_EXACT_ALARM` is denied by default for most newly installed apps targeting Android 13+. Calendar or alarm clock apps may declare `USE_EXACT_ALARM`. | https://developer.android.com/about/versions/14/changes/schedule-exact-alarms | Verified fact |
| `USE_EXACT_ALARM` is restricted to core alarm, timer, or calendar use cases, including a calendar app that shows event notifications. Misuse can block Play publishing. | https://support.google.com/googleplay/android-developer/answer/9888170?hl=en | Verified fact. Whether this planner qualifies is a review decision, not a guarantee. |
| Flutter 3.50 supports Android API 24–37 and iOS 15–27. | https://docs.flutter.dev/reference/supported-platforms | Verified fact |
| Current iOS pending local-notification limit | Current notification-center docs were not re-opened for a numeric limit. Technical research already recorded that the current page does not state the old 64 limit. | Unknown / needs validation on device |
| iOS local notifications survive reboot without opening the app | Not stated on the local-notification page opened today. | Unknown / needs validation |

## 9. Financial assumptions that need validation

| Assumption | Why it matters | Status |
| --- | --- | --- |
| MAU-to-paid conversion | Dominates revenue. | Unknown. Category download-to-paid is context only. |
| Annual versus monthly mix | Changes cash timing and retention. | Unknown. RevenueCat page conflicts. |
| Price of USD 4.99 monthly and USD 39.99 annual in the US | Sets ARPPU. | Assumption. Competitor band is verified; this product’s conversion at that price is not. |
| Turkey price of TRY 79.99 / TRY 599.99 | Turkey ARPPU is about USD 1.20 at the 22 December 2026 TCMB selling rate of 51.4670. | Assumption. Local competitor prices are verified; willingness to pay is not. |
| Store fee of 15% | Apple Small Business Program is 15% if enrolled. Without enrollment, Apple subscriptions are 30% in year one, then 15%. Google Play subscriptions are 10% + 5% billing in the US, UK, and EEA, and 15% in remaining markets including Turkey. | Fee schedules are verified facts. Enrollment is an operating assumption. |
| Paid CAC | Base modeled CAC is USD 50 per payer under stated funnel assumptions. AppTweak’s US Productivity Apple Ads median CPI is USD 3.58. | CPI is a vendor benchmark. CAC is an estimate. |
| Refund rate 4.7% | RevenueCat Productivity median. | Fact as a panel median. Assumption as this product’s rate. |
| Founder salary, legal review, and contractor build cost | Can erase the lean break-even. | Unknown. Salary is excluded from operating result. Legal cost was not quoted. |
| AI usage | Token prices are low. Uncapped use is not. | Usage is an assumption. MVP AI cost is zero because AI is out of MVP. |

Verified fee and price sources opened 2026-12-22:

- https://developer.apple.com/app-store/small-business-program/
- https://developer.apple.com/app-store/subscriptions/
- https://developer.apple.com/programs/whats-included/
- https://support.google.com/googleplay/android-developer/answer/112622?hl=en
- https://support.google.com/googleplay/android-developer/answer/6112435?hl=en
- https://www.revenuecat.com/state-of-subscription-apps
- https://www.apptweak.com/en/aso-blog/apple-ads-benchmarks
- https://supabase.com/pricing
- https://firebase.google.com/pricing
- https://platform.openai.com/docs/pricing
- https://www.tcmb.gov.tr/kurlar/today.xml
- https://www.tcmb.gov.tr/wps/wcm/connect/EN/TCMB%20EN/Main%20Menu/Statistics/Inflation%20Data/Consumer%20Prices

## 10. Gaps that could change the final decision

These are the gaps that matter. Any one of them can move the decision from conditional go to no-go, or the reverse.

1. **No interview with the intended first customer.** Public posts show language. They do not show that calendar-using adults will switch, or that they will pay.
2. **No measured day-7 or day-30 retention.** Adjacent lifestyle-app abandonment is high. Planner retention for this product is unknown.
3. **No switching test against TickTick, Structured, Google Calendar, or Apple Reminders.** TickTick already combines tasks, habits, and calendar. The typed-day gap is a hypothesis until people prefer it in a real morning.
4. **No reminder reliability test on current iOS and Android devices.** A planner that misses reminders fails the job, regardless of positioning.
5. **No price test.** Store prices show a personal band. They do not show that this app can convert inside that band.
6. **No Turkey willingness-to-pay evidence.** Local prices are much lower than a straight dollar conversion for several apps.
7. **Play checkout prices are unknown.** Android revenue cannot be modeled from App Store prices alone.
8. **Legal classification of habit data is unreviewed.** Water and exercise can be ordinary personal data or health-like data depending on what is stored. Medication, cycle, and diagnosis data stay out until counsel reviews them.
9. **Founder capacity is unknown.** The research assumes a small team. A solo .NET founder shipping Flutter, native alarm bridges, Turkish localization, and store operations is a capacity risk.
10. **Acquisition cost after launch is unknown.** Paid US productivity installs do not clear year-1 payer value on the category benchmark.

## 11. Questions that require real customer validation

- When yesterday’s plan lived in two apps, what was missed, and what did the person do next?
- Would they keep Google Calendar or Apple Calendar and add this app, or would they expect this app to replace the calendar?
- Is the painful moment the morning plan, the missed reminder, or the second app they forget to open?
- Which item types must sit on the same day: habits, chores, work, training, or all four?
- What would make them pay: calendar on the day, sync, stronger reminders, history, or something else?
- What price, in their currency, would they refuse?
- Which reminders do they still notice?
- After a missed habit, do they want a skip, a move, or a rolled chore?
- Would a Turkish-speaking user trust the Turkish date, time, and reminder copy?
- What would make them stop using the app in the first two weeks?

Until those answers exist, every retention, conversion, and switching figure in the final documents is an assumption.
