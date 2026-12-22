# Product decision

Prepared: 2026-12-22  
Decision: **CONDITIONAL GO**  
Status: strategy only. No application code. Existing research files were not modified.

This document defines the product that is worth testing. It does not authorize implementation. Development starts only after the validation thresholds in `GO-NO-GO-ANALYSIS.md` are met and the founder explicitly approves a build.

## 1. Decision in one page

There is a real job: people forget personal commitments, and they currently split the day across a calendar, a task or reminder app, and a habit or chore app. There is also a paid personal-planner category. Neither fact is enough to justify building the original all-in-one concept.

The original promise — one simple app for the entire day, habits, shopping, bills, sport, AI plans, and life admin — is too wide. TickTick, Todoist, Any.do, and Structured already market themselves as planners. Google Calendar and Apple Reminders are free defaults. Customer research records both a request for one place and a rejection of combo apps that do one side poorly.

The narrower product that can be defended is:

**A personal day view where a habit, a chore, a task, a training session, and a calendar event can sit together, each with the completion rule and reminder strength that item needs.**

That product is worth validating. It is not yet worth a full build. The missing evidence is switching, retention, reminder reliability, and willingness to pay.

## 2. Final market opportunity

### Is there a genuine market opportunity?

Yes, as a narrow paid niche. No, as a mass-market replacement for the phone calendar.

Evidence-based interpretation:

- Smartphone reach is high in the United States, United Kingdom, Germany, and Turkey. The market file cites official or statistical sources for those reach figures.
- People already pay for personal task and planner apps. Rechecked on 2026-12-22: TickTick Premium is US$49.99/year, Todoist Pro is US$60/year on the web, Structured lists a US yearly SKU of $39.99 among other SKUs.
- Free calendars and reminder apps cover the basic “put it on the clock” job. Paid demand exists only where the default is incomplete.

The paid category is large enough for a focused consumer business and too contested for a plan that assumes broad conversion of smartphone users. Published TAM ranges in the market file, USD 0.74–3.51 billion, are planning bounds from syndicated estimates. They are not a forecast for this app.

### Is the market already too crowded?

Yes, if the product is “another planner,” “another habit tracker,” or “an AI daily assistant.”

No named competitor in the competitor file clearly joins habit rules, chores, work, and training on one mobile day, with calendar read and a choice of reminder strength. That gap is an evidence-based interpretation of the competitor matrix. It is not proof that users will switch.

Most dangerous competitors:

| Competitor | Why it is dangerous |
| --- | --- |
| Google Calendar | Free default time surface. Tasks can sit on the calendar. |
| Apple Reminders | Free on Apple devices. Urgent reminders on iOS 26.2 can alarm through silent mode and Focus, per the competitor file’s Apple support citation. |
| TickTick | Closest combined product: tasks, habits, calendar, reminders. High ratings. Premium US$49.99/year, rechecked 2026-12-22. |
| Structured | Best visual day timeline in the reviewed set. Official help, reopened 2026-12-22, says it has no habit tracking, streaks, or completion percentages. Recurrence is a Pro feature. |
| Todoist | Default task system. Recurring tasks and basic reminders are free. Day layout and custom reminders are paid. |
| HabitNow, Routinery, Fabulous | Already serve habit and routine users. A habit-only launch would enter their market. |

### What customer problem is insufficiently solved?

The insufficiently solved problem is the join, plus the recovery after a miss.

People can already store a meeting, a habit, and a chore. They struggle when:

- the habit lives in a second app they forget to open;
- a moved meeting makes a training session look like a failed habit;
- a missed chore disappears or becomes a guilt object;
- reminders are either easy to ignore or noisy enough to silence;
- repeating a basic routine sits behind a paywall.

These points are evidence-based interpretations of customer research and competitor research. They still need interviews.

### Which customer segment has the strongest unmet need?

**First customer:** an adult who already uses a phone calendar for work, study, or appointments, and who still keeps habits, chores, or training somewhere else.

This segment is chosen because the job fails at the join between tools they already use. It is narrower than “everyone who wants to be organized.”

Rejected as the first segment:

| Segment | Why it is not first |
| --- | --- |
| Students as a price-led audience | Market research lists price sensitivity and “free tools are good enough.” |
| Household coordinators | Sharing is a payment reason in customer research, and multi-user setup is a known barrier. |
| Sports parents | The league app often owns the source schedule. Import is a later job. |
| Habit-only self-improvement users | Specialist apps already serve streaks and routines. |
| Work planners who want auto-scheduling | Motion and Sunsama already sell that job at a work-tool price. |

### What could make this product meaningfully different?

1. Typed items on one Today view, with different completion rules.
2. A missed item that can be moved, skipped, or rolled without faking completion.
3. Reminder strength chosen per item, with quiet hours and a daily cap.
4. Calendar events read onto the day the person already keeps.
5. Recurrence and the first reminder available without payment.
6. The same core day on iOS and Android.

“All-in-one” and “AI planner” are not differentiators. Competitors already use those claims.

### Is a Turkey-first strategy reasonable?

Turkey-first is reasonable for language, support, and reliability learning. It is not reasonable as the revenue strategy.

Verified facts:

- Turkey annual CPI was 30.08% in November 2026. TCMB table, accessed 2026-12-22.
- TCMB USD selling rate on 22 December 2026 was 51.4670.
- TickTick Turkey App Store, rechecked 2026-12-22: ₺129,99 monthly and ₺1.199,99 annual.
- Todoist Turkey App Store, rechecked 2026-12-22: ₺249,99 monthly and ₺1.999,00 annual.
- Todoist help lists a localized Turkey Pro price of USD 5 monthly or USD 42 yearly for direct billing.

At the recommended Turkey test price of TRY 599.99 annual, revenue per payer is about USD 11.66 before store fees. A Turkey-only business needs far more payers to cover the same fixed costs. Ship Turkish. Do not make Turkey the only paid market.

### Should the product be designed for global expansion from day one?

Design the data model, time zones, and English strings so expansion is possible. Do not launch global paid acquisition on day one.

Day-one languages: English and Turkish. Day-one stores: iOS and Android. Day-one paid test: United States storefront after retention is readable. UK and Germany follow only if the US paywall and refund rate are acceptable.

## 3. Positioning strategies

| | A. All-in-one daily life planner | B. Habit + routine + reminder management | C. AI-powered personal daily assistant |
| --- | --- | --- | --- |
| Promise | Organize the entire day and life admin in one app | Keep routines, habits, and reminders reliable without guilt or noise | Generate and rearrange the day automatically |
| Differentiation | Weak. Competitors already claim this. | Stronger if the day view and miss recovery are real. Habit tracking alone is crowded. | Weak. Motion, Sunsama, Structured, TickTick, Todoist, Any.do, and Routinery already expose AI or auto-planning. |
| Market potential | Broad wording, weak paid conversion evidence | Narrower, closer to the repeated forget-and-recover job | Attention is high. RevenueCat reports AI apps earn more per payer and churn faster. Planner-specific retention is unknown. |
| Competition | TickTick, Todoist, Any.do, Structured, OS defaults | HabitNow, Routinery, Fabulous, Streaks, plus TickTick habits | Motion, Sunsama, and AI features inside task apps |
| Monetization | Hard, because free defaults cover much of the job | Possible at a personal annual price if the daily loop is free and reliable | Possible as a capped paid add-on. Weak as the core subscription. |
| Implementation complexity | Highest. Shopping, bills, household sharing, sport logs, and AI expand scope before the day works. | Moderate if MVP stays on Today, recurrence, reminders, and typed completion. | High. Needs a server proxy, privacy review, cost caps, and a draft the user accepts. |
| Recommendation | Reject as the launch position | **Primary position**, with the typed day as the surface | Defer. Do not lead with AI. |

**Primary positioning: B, habit + routine + reminder management, delivered as a typed personal day.**

The product is not a pure habit tracker. Habits alone do not solve the calendar join. The product is also not an all-in-one life operating system. The launch sentence is:

**See today, keep the routines that matter, and recover a miss without rebuilding the day in three apps.**

## 4. Product definition

### Vision

A person can open one phone screen, see what today requires, and finish or honestly reschedule it.

### Mission

Help people remember and complete the personal commitments that calendars and single-purpose trackers leave behind, without turning planning into a second job.

### Target users

Primary: calendar-using adults whose habits, chores, or training currently live outside the calendar.

Secondary, after the individual loop retains: students with colliding deadlines and routines; household operators who first need a personal chore list.

Out of the first release: teams, clinicians, sports leagues, and children.

### Core problem

The day’s commitments are split across tools, reminders are unreliable or noisy, and a miss either disappears or becomes a broken streak. The tracking system becomes another thing to remember.

### Main value proposition

One Today view for the personal day, with habits, tasks, chores, sessions, and imported calendar events, plus reminders the person can trust and a miss they can recover.

### Why install this instead of Google Calendar, Apple Reminders, TickTick, Todoist, or a habit tracker?

The specific answer:

- Google Calendar shows time. It does not track a habit, a weekly training target, or a chore’s time since last done.
- Apple Reminders captures and alerts. It does not present a personal day that mixes habits, sessions, and calendar events, and it does not run on Android.
- Todoist is a task system. A day timeline and custom reminders sit on Pro. Habits are recurrence plus an extension, not a first-class day item.
- TickTick is the closest substitute. Its home model is lists, a habit module, and calendar views. Free habits stop at 5, rechecked on the upgrade page on 2026-12-22. A timed habit can appear on the calendar; the day is not built as one typed timeline.
- Structured owns the visual day and, by its own help page on 2026-12-22, does not track habits, streaks, or completion percentages. Recurring tasks require Pro.
- A habit tracker can keep a streak and still leave meetings and chores in other apps.

Someone should install this app only if they currently open a calendar and at least one other tool to get through a normal day, and if this app lets them complete that day from Today. If they are already satisfied with TickTick or Structured, there is no honest reason to switch. That is a validation question, not a slogan.

### Key differentiators

- Typed day, not a generic list with a habit add-on.
- Miss recovery that does not fake a completion.
- Reminder strength and quiet hours designed against notification fatigue.
- Free daily loop, including recurrence.
- iOS and Android parity for the core day.

### Product principles

1. Today is the product. Other screens exist to feed Today.
2. Creating an item starts with a name. Detail is optional.
3. A miss stays visible until the person acts.
4. Reminders serve the person’s items. The app does not send tips, streak warnings, or upgrade nags as notifications.
5. The free tier can run a real day.
6. The app sits beside the existing calendar. It does not require the person to rebuild meetings.
7. Platform limits are described honestly. A reminder is not promised as an alarm unless alarm mode is on and the OS allows it.
8. Health-like data stays out until legal review.

### Features that should deliberately not be included

- Team projects and workplace admin
- Two-way calendar editing in the first release
- Household sharing in the first release
- Sports-league import
- Training-load logs
- Coaching journeys, social feeds, and streak pets
- AI day rearrangement in the first release
- Medication, cycle, mood, or diagnosis tracking
- A hard paywall on recurrence or the first reminder
- A lifetime purchase before support cost is known

## 5. Recommended commercial shape

Freemium. One Pro subscription. Annual plan shown first. Monthly plan available.

Free must include Today, create, recurrence, completion, snooze, reschedule, one standard reminder, and read-only calendar events.

Pro should sell the things people already pay other apps to finish after the free day works: cross-device sync, longer history, extra reminders, alarm mode, and later a capped AI draft.

Do not put essential usability behind the paywall. Details are in `FINANCIAL-MODEL.md`.

## 6. What this decision does not claim

- It does not claim that users will switch from TickTick or Structured.
- It does not claim that 2.5% of monthly active users will pay.
- It does not claim that Turkey can carry the business.
- It does not claim that AI will retain users.
- It does not claim that reminders will behave like the built-in Clock app.

Those claims remain assumptions or unknowns. The next step is validation, described in `PRODUCT-ROADMAP.md` and `GO-NO-GO-ANALYSIS.md`.
