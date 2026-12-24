# Product roadmap

Prepared: 2026-12-22  
Status: plan only. No application development starts from this document.

The next phase is validation. A build starts only if the validation thresholds in `GO-NO-GO-ANALYSIS.md` are met and the founder explicitly approves implementation.

## 1. Sequence

```mermaid
flowchart LR
  V[Validation] --> S[Notification spike]
  S --> M[MVP build]
  M --> B[Closed beta]
  B --> L[Public launch]
  L --> G[Growth]
```

| Phase | Purpose | Exit |
| --- | --- | --- |
| Validation | Learn whether the first customer will switch, pay, and return, before a full app exists | Pass, change, or abandon |
| Notification spike | Prove reminder scheduling on current iOS and Android devices | Device matrix recorded |
| MVP | Ship the P0 scope in `MVP-SCOPE.md` | Beta-ready build |
| Closed beta | Measure activation, reminder delivery, and day-14 return | Continue, revise, or stop |
| Public launch | English and Turkish listings, free daily loop, US price test | First renewal and refund read |
| Growth | UK and Germany, referral, capped paid tests | Spend only where payback is observed |

## 2. Validation phase

Do this before writing the application.

| Test | What it can prove | What it cannot prove |
| --- | --- | --- |
| 12–15 customer interviews | Whether the join between calendar and habits is a real weekly pain | Population conversion |
| Landing page, English and Turkish | Whether the narrower promise earns an email | Retention |
| Waitlist | Whether people will ask to be notified | That they will install |
| Clickable prototype | Whether Today, create, and miss recovery are understandable | Store conversion |
| Competitor switching test | Whether a TickTick, Structured, Calendar, or Reminders user will try the prototype for a real morning | Long-term switch |
| Pricing test on the landing page | Stated price reaction | Actual payment |
| Small paid waitlist ads | Whether a click can be bought at a tolerable cost | Subscriber CAC |
| Store pre-registration | Later, after a build exists | Demand before the product is real |

Interview screen: adults who used a phone calendar in the last week and also used a habit, chore, reminder, or training tool. Include Turkish-speaking and English-speaking participants. Do not recruit only people who like the idea.

Prototype tasks: create a weekday habit, place it on Today beside a calendar event, complete it, miss an item, and recover it.

Success and failure thresholds are in `GO-NO-GO-ANALYSIS.md`.

## 3. MVP phase

Start only after validation pass and explicit approval.

Order of work:

1. Device spike: local notifications, permission denial, reboot, time-zone change, Focus or Do Not Disturb, and AlarmKit on iOS 26.
2. Offline Today, create, recurrence, completion, and miss recovery.
3. Local reminders, snooze, and notification actions.
4. Calendar read.
5. Optional account, sync, export, and deletion.
6. English and Turkish, including a fluent Turkish review.
7. Paywall only on sync, history, extra reminders, and alarm mode.

Out of this phase: AI, widgets, sharing, two-way calendar write, family plan.

Technical shape, if a build is approved:

| Decision | Recommendation |
| --- | --- |
| Client | Flutter, with a native bridge for alarms, exact reminders, widgets later, and calendar access |
| Why not MAUI by default | Founder skill is .NET, and MAUI still needs platform notification code. Flutter is the better fit for a custom day surface. MAUI is the fallback only if the team will not work outside .NET |
| Why not two native apps | A small team should not maintain two clients unless the notification spike shows Flutter cannot schedule the required alarms |
| Local storage | SQLite as the source of truth |
| Backend | Supabase Postgres, Auth, and row-level security. Custom ASP.NET Core is justified later, when calendar webhooks, sharing, or sync rules outgrow database policies |
| Auth | Sign in with Apple and Google, optional until sync |
| Sync | Local write first, outbox, last write wins, completions stored as events |
| Reminders | Scheduled on the device. Push is not the 07:00 engine |
| Push | FCM and APNs for cross-device events |
| Analytics | Consent-aware product events. No activity titles in analytics |
| Crash reporting | Firebase Crashlytics or equivalent |
| Hosting | One Supabase region, with KVKK and GDPR transfer review before Turkey, UK, or EU launch |
| AI | Absent from MVP. Later, server-side proxy, paid tier, per-user cap |

Reminder promises:

| Class | Examples |
| --- | --- |
| Guaranteed only after permission and a successful schedule | A local notification can be requested for a chosen time. iOS can repeat a calendar trigger. |
| Possible with restrictions | Time Sensitive notifications, if the user allows them. AlarmKit on iOS 26 after authorization. Android exact alarms after the required permission. |
| Cannot be reliably promised | Every reminder rings through silent mode. Android repeating alarms are exact. Push arrives at the minute. Reminders fire after permission is denied. |

## 4. Beta launch

Closed beta on iOS and Android. English and Turkish. No broad paid campaign.

Measure:

- Time to first saved item
- Share who create and complete one item on day 0
- Reminder delivery on the tester’s device
- Permission grant and denial
- Day-7 and day-14 return with at least one completion
- Create and recovery success without help

Do not add features during beta unless a P0 flow fails.

## 5. Public launch

### Turkey

Use Turkey to test Turkish copy, reminder reliability, and local price display. Do not judge the business on Turkey revenue per payer.

### English-language international launch

United States storefront first for the paid test. UK and Germany after the US refund rate and paywall can be read.

### App Store and Google Play

- Name and subtitle state the typed day and reminders, not “all-in-one life OS” and not “AI planner.”
- Screenshots show Today with a habit, a task, and a calendar event.
- No incentivized ratings, no misleading screenshots, no keyword stuffing.
- Privacy labels match the data actually collected.
- Pre-registration can be used once a store listing exists.

AppTweak, opened 2026-12-22, says around 65% of App Store downloads happen after a search. That is a vendor statement about App Store discovery. It supports investing in the listing. It does not forecast this app’s rank.

### Website

One page: the job, three screenshots, English and Turkish, waitlist or store links, price, and a plain cancel statement. No fake user counts.

### Channels

| Channel | Role | Constraint |
| --- | --- | --- |
| Store search | Primary discovery | Listing must show the day, not a feature collage |
| TikTok, Instagram, YouTube | Show one morning planned and recovered | Do not buy broad awareness before retention |
| Reddit and communities | Listen and answer. Do not spam | Promotional posting is a poor fit |
| Influencer tests | Small tracked codes with ADHD, study, or training creators | No large prepaid packages |
| Referral | After day-30 retention holds | Reward Pro time, not cash, until fraud cost is known |
| Paid ads | Capped learning budget | Stop if payback is not visible |
| Content | Planning and routine searches | Slow, and appropriate early |

## 6. First 30 days after public launch

- Publish iOS and Android listings in English and Turkish.
- Free tier runs the daily loop.
- Instrument activation, day-7 return, reminder delivery, paywall view, purchase, refund, and cancel reason.
- Recruit from the waitlist, personal networks, and store search.
- Fix reminder failures before any new feature.
- No family plan, lifetime SKU, or AI.

## 7. First 90 days

Days 1–30: launch and reliability.  
Days 31–60: interview retained and churned users. Test one nearby annual price against USD 39.99. Start a small US search-ads test only if day-30 retention is at least in the continue band.  
Days 61–90: read monthly renewals. Decide whether the Turkey price converts or whether Turkey remains a free-tier market for now. Keep or kill paid spend using payback.

## 8. First 12 months

| Months | Focus |
| --- | --- |
| 0, before build | Validation and notification spike |
| 1–3 after approval | MVP and closed beta |
| 4–6 | Public launch, US price test, reminder reliability |
| 7–9 | UK and Germany if the US read is acceptable. Widgets if Today retention holds |
| 10–12 | Referral if retention holds. Alarm mode if the spike passed. AI only if a capped test improves week-4 return |

## 9. Metrics

Acquisition:

- Store page view to install
- Waitlist to install, once a build exists
- Cost per install, only on paid tests
- Organic share of installs

Activation:

- First item created on day 0
- First item completed on day 0
- Notification permission result

Retention:

- Day-7 and day-30 return with at least one completion
- Reminder action rate
- Share of users who still have a repeating item after 14 days

Revenue:

- MAU-to-paid conversion
- Annual share
- Refund rate
- First renewal
- Cancel reason

Reliability:

- Scheduled reminder failures
- Reboot recovery on Android
- Sync failure rate
- Crash-free sessions

Vanity metrics to ignore as success: downloads, registered accounts, and social followers.
