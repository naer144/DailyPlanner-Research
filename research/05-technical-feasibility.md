# Technical feasibility: daily planner and life-management app

**Prepared:** 2026-12-22  
**Access date for official documentation cited here:** 2026-12-22  
**Status:** architecture research only. No application code.  
**Decision this brief supports:** whether a small team can ship a reliable iOS and Android MVP, and which technical shape to use.

Claim tags:

- **Fact:** documented platform, store, or vendor behavior on the cited page.
- **Estimate:** a cost or volume figure derived from stated assumptions.
- **Hypothesis:** a design belief that still needs a device test or a spike.
- **Unknown:** not confirmed on an opened official page.

This brief does not choose pricing, a beachhead market, or a visual design. Those belong to later product and financial work.

## 1. Executive summary

The product is technically feasible for a small team when the product promise stays inside what the operating systems guarantee.

**Recommendation.** Build the MVP in Flutter, with a small native bridge for alarms, exact reminders, widgets, and calendar access. Keep the day plan, habits, completions, and reminder schedule in a local SQLite database. Sync to Supabase Postgres when the user has an account. Use Firebase Cloud Messaging and Apple Push Notification service for cross-device and server events. Schedule time-critical reminders on the device. Keep AI optional, server-side, and off the reminder path.

**Why this shape.** Reminder reliability, offline use, and a custom day timeline are client problems. A custom ASP.NET Core backend would use existing .NET and PostgreSQL skill, and it is a reasonable later step. Supabase already provides Postgres, auth, storage, and row-level security, so the team’s SQL experience still applies on the faster MVP path.

**Realistic reminder promise.** A scheduled reminder can alert the user when notification permission is granted and the operating system allows delivery. On iOS, ordinary notifications follow Focus and the mute switch. AlarmKit, available from iOS 26, can override Focus and silent mode after a separate user authorization. On Android, exact alarms need a special permission, repeating alarms are inexact, and alarms are cleared on reboot until the app reschedules them. The app should describe reminders as reliable under those conditions, and describe alarm-grade alerts as a separate opt-in mode.

**Research inputs.** `research/01-market-analysis.md` and `research/02-competitor-analysis.md` are on `main`. `research/03-customer-research.md` was read from branch `cursor/customer-discovery-research-6df5` because that file was not on `main` when this brief was written. Customer research is secondary public evidence, not interviews.

## 2. Technical drivers from existing research

| Driver | Source | Technical implication |
| --- | --- | --- |
| iOS and Android consumer apps | Market analysis, section 2.3 | One product, two store builds, shared domain logic |
| Turkey, US, UK, Germany | Market analysis, section 2.6 | KVKK and GDPR both apply if those users are served. Cross-border hosting needs a transfer mechanism |
| Free OS calendars and reminders are substitutes | Market analysis, sections 2.4 and 2.5 | Calendar read is a core integration. The first release can sit beside the system calendar |
| Reminder reliability and notification fatigue | Customer research, problems 1 and 2 | Separate gentle reminders from alarm-grade alerts. Let the user choose strength per item |
| Habits, tasks, calendar, chores, and sports live in different places | Customer research, problem 4; competitor analysis, section 10 | One local timeline model with typed items: habit, task, event, training session |
| Sync and calendar connection are reasons people pay | Customer research, section 4 | Local-first storage. Sync is an account feature. The first reminder works before sign-in |
| Health-like habit data raises GDPR and UK GDPR duties | Market analysis, section 9.2 | Keep mood, medication, cycle, and diagnosis data out of the MVP until legal review is done |
| AI apps earn more per payer and churn faster in one panel | Market analysis, section 5.5 | AI can help capture and weekly review. Creating and completing an activity works without AI |
| Notification permission failures and sync gaps destroy trust | Customer research, section 5, item 12 | Permission education, reboot reschedule, and a visible “reminders may be delayed” state |

**Non-goals for the MVP.** Team workspaces, two-way calendar write, watch apps, clinical claims, on-device model hosting, and a custom multi-region backend.

**Unknown drivers.** Team size beyond “small team,” existing Apple and Google developer accounts, and whether the first release includes Turkey. Architecture below assumes a small team, both stores, and users in the four named markets.

## 3. Mobile framework comparison

Scores are **[Hypothesis]** judgments against this product, not measured benchmarks. 1 = weak, 5 = strong.

| Criterion | Flutter | React Native | Native Swift + Kotlin | .NET MAUI |
| --- | --- | --- | --- | --- |
| Development speed for a small team | 5. One UI codebase | 4. One JS codebase; native modules still needed | 2. Two apps | 4. One C# codebase, familiar to a .NET team |
| UI quality and flexibility for a custom day timeline | 5. Own rendering; timeline and drag are straightforward | 4. Native components; complex timeline needs care | 5. Full platform UI | 3. Capable, less proven for a dense custom timeline |
| Performance for lists, timeline, and local queries | 4. Sufficient if lists are virtualized | 4. Sufficient for this UI | 5. Highest ceiling | 3. Adequate; more platform variance |
| Native API access | 4. Plugins plus platform channels | 4. Native modules | 5. Direct | 3. Platform code required; official MAUI docs say local notifications need a platform implementation |
| Notification reliability | 4. Same OS limits as everyone; native bridge for AlarmKit and exact alarms | 4. Same OS limits; community notification libraries | 5. Direct access to AlarmKit, AlarmManager, and notification actions | 3. Same OS limits, plus an extra abstraction |
| Background execution | 3. OS limits apply to every framework | 3. Same | 4. Direct, still OS-limited | 3. Same OS limits |
| Plugin ecosystem | 4. Broad mobile plugin set | 5. Large JS ecosystem | 5. First-party APIs | 3. Smaller mobile plugin set |
| Maintenance | 4. One codebase; yearly OS updates still need native work | 3. Native module and library churn | 2. Two release trains | 3. MAUI major versions have a shorter support window than .NET itself |
| Developer availability | 4. Common for mobile startups | 5. Large hiring pool | 3. Need both iOS and Android specialists | 3. Smaller mobile MAUI pool; strong if the team is already .NET |
| Long-term scalability | 4. Can add native modules without rewriting the app | 4. Same | 5. Best long-term control | 3. Workable, higher risk of fighting the framework on alarms and widgets |
| Fit with existing .NET and PostgreSQL experience | 3. New client language; backend can still be Postgres | 3. Same | 2. Two new client stacks | 5. Closest to current .NET skill |

**Facts used in the comparison**

- Flutter 3.50 supports Android API 24–37 and iOS 15–27. https://docs.flutter.dev/reference/supported-platforms. Page updated 2026-11-11.
- React Native’s core platforms are Android and iOS. Desktop and web are partner or community projects. https://reactnative.dev/ and https://reactnative.dev/docs/out-of-tree-platforms.
- .NET MAUI 11 was released 2026-11-10 and is supported until 2028-05-09. MAUI 10 support ends 2027-05-11. A MAUI major version is supported for at least 6 months after the next major release. https://dotnet.microsoft.com/en-us/platform/support/policy/maui. Updated 2026-12-07.
- Microsoft’s MAUI local-notification guide says each platform needs its own native implementation, abstracted behind a cross-platform interface. https://learn.microsoft.com/en-us/dotnet/maui/platform-integration/local-notifications

**Recommendation.** Flutter for the MVP and the commercial product, with native Swift and Kotlin only at the edges: AlarmKit, exact alarms, notification actions, widgets, and calendar permission. Native-only is the better choice if the team already has both mobile specialists and no need to ship both stores quickly. MAUI is the better choice only if the team will not hire or learn outside .NET and accepts more platform-specific notification work. React Native is viable, especially with Expo, and is the fallback if the team is already strong in React. It is not preferred here because the timeline UI and alarm bridge are the product, and Flutter’s rendering model is a better fit for that custom surface. **[Hypothesis]**

Rejected for MVP: two fully native apps, unless reminder reliability testing shows Flutter’s notification plugins cannot schedule AlarmKit or exact alarms correctly. That spike should happen before the rest of the app is built.

## 4. Notification system

A planner can schedule local alerts. It cannot guarantee alarm-clock behavior in every Focus, battery, and permission state.

### 4.1 What is guaranteed, best-effort, and restricted

| Behavior | iOS | Android | Class |
| --- | --- | --- | --- |
| Local notification while the app is closed | System delivers a scheduled local notification if the app is not running. **Fact.** https://developer.apple.com/documentation/usernotifications/scheduling-a-notification-locally-from-your-app | AlarmManager can start the app’s receiver if the app is not running. **Fact.** https://developer.android.com/reference/android/app/AlarmManager | Guaranteed only after permission and a successful schedule |
| Push notification | APNs delivery is best-effort. The opened pages do not promise instant delivery | FCM delivery is best-effort. Force-stop can block messages until the app is opened again. **Fact** for Flutter FCM docs: https://firebase.google.com/docs/cloud-messaging/flutter/receive-messages | Best-effort |
| Scheduled local notification | `UNCalendarNotificationTrigger` and `UNTimeIntervalNotificationTrigger`. **Fact** | `AlarmManager` exact or inexact. **Fact** | Guaranteed timing only within the rules below |
| Recurring notification | A calendar trigger with `repeats: true` is rescheduled by the system after delivery. **Fact.** Same local-notification page | Since Android 4.4, all repeating alarms are inexact. **Fact.** https://developer.android.com/develop/background-work/services/alarms | iOS repeating local alerts: supported. Android repeating exact alerts: not available through repeating-alarm APIs |
| Multiple reminders for one activity | App schedules multiple requests with different identifiers. No opened Apple page forbids this | App schedules multiple alarms. No opened Android page forbids this | App design, subject to pending-count limits |
| Custom sound | Custom sound must be under 30 seconds, or the system plays the default sound. **Fact.** https://developer.apple.com/documentation/usernotifications/unnotificationsound | Channel sound is user-controllable after the channel is created. **Fact.** https://developer.android.com/develop/ui/views/notifications/channels | Supported, with format and length limits on iOS |
| Silent notification | Passive interruption adds the notification to the list without lighting the screen or playing a sound. **Fact.** https://developer.apple.com/documentation/usernotifications/unnotificationinterruptionlevel | `IMPORTANCE_LOW` makes no sound. After a channel is created, the user can change its sound and importance. **Fact.** https://developer.android.com/develop/ui/views/notifications/channels | Supported |
| Snooze and postpone | AlarmKit’s sample uses a Repeat secondary button that re-triggers the alarm after a configured interval. **Fact.** https://developer.apple.com/documentation/alarmkit/scheduling-an-alarm-with-alarmkit. Ordinary notifications can use a Snooze action that schedules a new local notification. **Hypothesis** for that product flow | App can offer Snooze as a notification action and schedule a new alarm. **Hypothesis** for the product flow | Best-effort. The new time must be scheduled explicitly |
| Notification actions: complete, snooze, reschedule | Notification categories and actions are part of the User Notifications framework. **Fact.** https://developer.apple.com/documentation/usernotifications/unusernotificationcenter | A notification can offer up to three action buttons. The Android guide uses snoozing a reminder as an example. **Fact.** https://developer.android.com/develop/ui/views/notifications/build-notification | Supported. Completing from the notification must update local data even if the app UI is closed |
| App closed | Local notifications still deliver. **Fact** | Alarms still fire if scheduled and permitted. **Fact** | Supported |
| Device restart | Current `UNUserNotificationCenter` docs do not state reboot behavior. Deprecated `UILocalNotification` docs said the system delivers even if the app is not running. Reboot survival for current local notifications is **Unknown** until a device test | All alarms are canceled on shutdown. The app must reschedule on `BOOT_COMPLETED`. **Fact.** AlarmManager reference and alarms guide | Android: restricted unless the app reschedules. iOS: test before promising |
| Time zone change | Calendar triggers use date components. The opened trigger page does not fully specify travel behavior. **Unknown** in full. Product should store an IANA time zone and reschedule when the zone changes | RTC alarms use wall-clock time and are affected by time zone. Elapsed-realtime alarms are not. **Fact.** Alarms guide | Best-effort unless the app reschedules |
| Daylight saving | Same as time zone: not fully specified on the opened iOS trigger page. **Unknown** | Wall-clock RTC alarms follow the locale clock. **Fact** that RTC depends on current locale | Reschedule on time-change broadcasts. Do not assume a one-time UTC instant is enough for “every day at 07:00” |
| Exact timing | Local notifications are delivered by the system at the trigger time. Focus and mute can still silence an ordinary notification | Exact alarms need `SCHEDULE_EXACT_ALARM` or `USE_EXACT_ALARM` when targeting Android 12+. **Fact** | Restricted by permission and policy |
| Android exact-alarm permission | Not applicable | `SCHEDULE_EXACT_ALARM` is user-granted and denied by default for many new installs targeting Android 13+. `USE_EXACT_ALARM` is auto-granted only for alarm, timer, or calendar apps whose core function needs exact timing, and Play reviews that use. **Fact.** https://developer.android.com/about/versions/14/changes/schedule-exact-alarms and https://support.google.com/googleplay/android-developer/answer/9888170 | Restricted |
| iOS permission | App must request authorization for alerts, sounds, and badges. **Fact.** Notification center docs | Android 13+ requires `POST_NOTIFICATIONS`. New installs have notifications off until the user allows them. **Fact.** https://developer.android.com/develop/ui/compose/notifications/notification-permission | Restricted by user choice |
| Battery optimization and Doze | Background refresh timing is controlled by the OS. A developer-forum post notes that background refresh is not guaranteed. **Hypothesis** until measured on device | The alarms guide says alarms do not fire in Doze and are deferred until Doze ends, and it also lists an exact alarm as a way to work while idle. `setExactAndAllowWhileIdle` is documented to fire even when battery-saving measures are in effect. `setAlarmClock` leaves low-power modes and uses more battery. **Fact.** Alarms guide | Best-effort under battery saver |
| Do Not Disturb / Focus | Active notifications do not break through Focus. Time Sensitive can break through if the user allows it, and the user can turn that off. Critical alerts need an Apple entitlement and user approval. AlarmKit alarms override Focus and silent mode after AlarmKit authorization. **Fact** | Do Not Disturb and channel settings can silence notifications. Full-screen intent behavior was not re-verified on an opened page in this pass | Restricted |
| Grouping | Notification summary can collect notifications. **Fact** from WWDC21 session 10091 | Channels and channel groups organize settings. Groups are presentation, not delivery behavior. **Fact** | Supported |
| Pending scheduled count | Deprecated `UILocalNotification` docs state that the system keeps the soonest-firing 64 notifications, and that automatically rescheduled notifications count as one. **Fact.** Current `UNUserNotificationCenter` docs do not state a numeric limit. **Fact** that the number is absent from that page. A developer post on the Apple User Notifications forum, listed as about 3 weeks old on 2026-12-22, reports that 500 `add` calls succeeded and only the last 64 pending requests were retained. That is a community report, not an API guarantee. Treat 64 as a planning limit and confirm it on device | No official maximum pending alarm count was found on the opened AlarmManager pages. **Unknown** | iOS: design a rolling window of the soonest reminders. Android: measure on device |
| Permission denied | App cannot present authorized notification types. Settings can be opened by the user | If the user denies `POST_NOTIFICATIONS`, the app cannot send ordinary notifications. **Fact** | The planner still works. Reminders do not. The UI must say so |

### 4.2 Realistic product promises

Promise:

- A reminder the user scheduled can appear at the chosen local time when notification permission is granted and the OS is not restricting delivery.
- The user can complete, snooze, or open the item from the notification, subject to device testing.
- After reboot on Android, reminders are restored the next time the boot receiver runs, if the app was opened at least once.
- Alarm-grade alerts are a separate, opt-in mode: AlarmKit on iOS 26+, and an exact alarm or alarm-clock style alert on Android when the exact-alarm permission is granted.

Do not promise:

- That every reminder rings through silent mode, Focus, or Do Not Disturb.
- That a reminder fires if the user denied notification permission.
- That Android repeating reminders are exact.
- That the app behaves like the built-in Clock app on every OS version.
- That push notifications are the reminder engine. Push needs a network and is not the right tool for “07:00 every weekday.”

### 4.3 Recommended reminder design

1. Store each reminder as local wall time plus time zone, not only as a UTC instant.
2. Schedule the next occurrences locally. On iOS, keep a rolling window under the system pending limit and replenish it when the app opens, when a notification is delivered if the OS wakes the app, and when the time zone changes.
3. Use ordinary notifications for habits and chores. Use Time Sensitive only for user-marked important items, and only if the entitlement is present.
4. Offer AlarmKit on iOS 26+ for items the user marks as “alarm.” Keep a notification fallback for older iOS versions, and say that fallback cannot override silent mode.
5. On Android, request `POST_NOTIFICATIONS` in context. For exact reminders, prefer `SCHEDULE_EXACT_ALARM` unless Play review accepts `USE_EXACT_ALARM` for this app’s core calendar-and-reminder function. **[Hypothesis]** that a planner with event notifications may qualify as a calendar app; Play policy lists calendar apps that show event notifications, and qualification is a review decision.
6. Use `setAlarmClock` only for true alarm-grade items. Use inexact alarms for low-stakes nudges.
7. On boot, time-zone change, and exact-alarm permission grant, rebuild the schedule from the local database.
8. If permission is denied, keep the in-app day view and show which reminders will not fire.

## 5. Offline-first architecture

### 5.1 Local database

| Option | Fit |
| --- | --- |
| SQLite | Best MVP store. Works offline, handles recurrence history, and is available on both platforms. Flutter can use a SQLite wrapper. Native apps can use SQLite or Room/GRDB |
| Realm or a document store | Possible, weaker fit for relational history, stats, and SQL export |
| Server database only | Rejected. The product must create and complete items with no network |

**Recommendation.** SQLite on device is the source of truth for the day plan. **[Hypothesis]** that SQLite stays sufficient past 100k users, because each user’s history stays on that user’s devices and the server stores the synced copy.

### 5.2 Sync, conflicts, and offline actions

MVP sync model:

- Every row has a stable id, `updated_at`, `deleted_at`, and a device id.
- The device writes locally first, then queues an outbox record.
- The server accepts the outbox in order per user.
- If upload fails, the outbox retries with backoff when the network returns. The local write stays visible during retry. **[Hypothesis]** that exponential backoff is enough for MVP traffic.
- Conflict rule for MVP: last write wins per record, except completion. A completion is a separate event with its own timestamp, so two devices completing the same habit keep both completion events.
- Deletes are tombstones until every device has seen them.

This is enough for one person with a phone and a later tablet. It is not a collaborative editor.

Offline behavior:

- Create, edit, complete, snooze, and reschedule all work offline.
- Reminder scheduling is local and does not need the network.
- Calendar import can be stale offline. Show the last imported events and the import time.
- AI features need the network. The rest of the app does not.

### 5.3 Backup, restore, and multi-device

- Account sync is the backup. A signed-in user can restore on a new phone.
- Also offer a local export file, so a user without an account can keep a copy.
- Do not rely on Android Auto Backup or iCloud device backup as the only copy of planner data. Those systems are outside the app’s conflict rules. **[Hypothesis]**
- Multi-device sync is a paid or account feature only if product strategy wants that. Technically it can ship in MVP if auth is in MVP.

### 5.4 Future scale

Keep the same local database. Add a sync service only when conflict volume, calendar webhooks, or shared family plans exceed what Supabase row sync can do cleanly. Do not start with a custom conflict engine.

## 6. Backend and infrastructure

The task notes existing .NET and PostgreSQL experience. That favors Postgres. It does not by itself justify operating a custom API on day one.

| Criterion | Firebase | Supabase | Custom ASP.NET Core + PostgreSQL | Other managed option |
| --- | --- | --- | --- | --- |
| Authentication | Strong. Most auth methods are no-cost. **Fact.** Firebase pricing plans | Built-in auth, 50,000 MAU on Free, 100,000 on Pro. **Fact.** https://supabase.com/pricing | Team builds and patches auth | AWS Amplify or Azure are viable; not priced in this pass |
| Database | Firestore is a document store. Fine for sync, weaker for SQL stats and export | Postgres. Fits relational plans, history, and the team’s SQL experience | Postgres, full control | Depends on vendor |
| Push | FCM is no-cost. **Fact.** https://firebase.google.com/pricing | No first-party push product confirmed on the pricing page. Use FCM or APNs | Same: FCM and APNs | Same |
| File storage | Cloud Storage, paid beyond quota | 1 GB free, 100 GB on Pro. **Fact** | S3, Azure Blob, or similar | Vendor storage |
| Analytics | Firebase Analytics is no-cost. **Fact** | Not a full analytics suite | Team adds a tool | Vendor-specific |
| Background jobs | Cloud Functions, paid beyond quota | Edge Functions: 500,000 free, 2 million on Pro. **Fact.** Billing docs updated 2026-12-18 | Full control, more operations | Vendor jobs |
| Real-time sync | Firestore listeners are mature | Realtime is available; Pro includes 5 million messages. **Fact** | Team builds sync | Vendor-specific |
| Cost at 1k MAU | Likely within free quotas if reads stay modest. **Estimate** | Free plan may pause after 1 week of inactivity and is not a production plan. Pro starts at $25/month. **Fact** | Hosting plus engineer time. No Azure quote was opened, so no dollar figure is claimed | Unknown |
| Cost at 10k MAU | Firestore read/write volume can leave the free daily quota. **Estimate** | Pro $25/month includes 100,000 MAU. **Fact** | Higher than Supabase until the custom API earns its keep. **Hypothesis** | Unknown |
| Cost at 100k MAU | Usage billing; needs a measured read model | Pro still includes 100,000 MAU, then $0.00325 per extra MAU. Compute may need a larger instance. Larger-compute price was not captured. **Fact** for MAU; **Unknown** for the compute step-up | Can be cheaper at large scale if the team operates it well. **Hypothesis** | Unknown |
| Operational complexity | Low for mobile, higher if the data model fights documents | Low to medium | Highest | Medium |
| Vendor lock-in | High. Firestore and Firebase Auth are specific | Medium. Postgres can be exported | Lowest data lock-in, highest operational lock-in to the team | Medium |

**Recommendation.** MVP backend is Supabase in one region, plus FCM for Android push and APNs for iOS push. Use Supabase Auth with Sign in with Apple and Google. Store planner data in Postgres with row-level security. Keep reminder scheduling on the device.

Use Firebase only for Cloud Messaging, and optionally Crashlytics. Do not put the planner database in Firestore unless the team later prefers document sync over SQL.

Move to ASP.NET Core when one of these is true: calendar webhook processing, family sharing, or sync rules become awkward in database policies; or the team needs a dedicated API for AI redaction and billing. The .NET skill is an advantage at that point, not a reason to start there.

### 6.1 Cost estimates

Assumptions, all **[Estimate]**:

- Monthly active users equal the planning tiers 1,000, 10,000, and 100,000.
- Production uses Supabase Pro at $25/month, because the Free plan pauses inactive projects.
- FCM message cost is $0.
- No large file attachments in MVP.
- AI is optional and priced separately in section 7.
- Store fees, salaries, and Apple/Google developer fees are outside this infrastructure estimate.

| Tier | Supabase | Push | AI, if 10% of MAU make 20 small requests/month | Infrastructure total, excluding AI | Infrastructure total, including that AI use |
| --- | --- | --- | --- | --- | --- |
| 1,000 MAU | $25 | $0 | about $0.70 | about $25 | about $26 |
| 10,000 MAU | $25 | $0 | about $7 | about $25 | about $32 |
| 100,000 MAU | $25, unless compute or egress exceeds included quotas | $0 | about $70 | $25 plus any compute step-up | about $95 plus any compute step-up |

AI math uses GPT-6 Luna standard short-context rates from https://developers.openai.com/api/docs/pricing: $0.10 per 1M input tokens and $0.50 per 1M output tokens. Assumed request: 1,500 input tokens and 400 output tokens. Cost per request = 1500/1e6*0.10 + 400/1e6*0.50 = $0.00035. At 1,000 MAU, 100 users × 20 requests × $0.00035 = $0.70. These are planning estimates, not a vendor quote. Regional processing adds 10% for models released on or after 2026-03-05. **Fact** from the same pricing page.

Firebase alternative at the same tiers cannot be priced honestly without a read/write model. Firestore’s no-cost quota on the pricing page is 50,000 reads/day and 20,000 writes/day for Standard edition. A sync-heavy planner can exceed that. **Fact** for the quota; **Estimate** that 10,000 daily users can exceed it.

## 7. AI integration

AI is optional. The planner must work with AI turned off.

| Feature | Needs AI? | MVP stance |
| --- | --- | --- |
| Natural-language activity creation | Helpful, not required | Later. A structured form ships first |
| Text description to a daily schedule | Yes | Later, and always show a draft the user accepts |
| Smart rescheduling | A rules engine can move unfinished items. AI is optional | MVP uses rules: move to the next free slot or to tomorrow |
| Routine recommendations | Can start from templates and completion history | MVP uses templates. AI suggestions later |
| Weekly summaries | Stats can be computed without AI. AI can write the paragraph | MVP shows counts and streaks. AI prose later |

Cost implications are in section 6.1. Additional controls:

- Send the model only the text needed for that request. Do not send the full calendar by default.
- Do not use a free AI tier that trains on customer content for production. Gemini’s pricing page says Free-tier content is used to improve Google products, and Paid-tier content is not. **Fact.** https://ai.google.dev/gemini-api/docs/pricing
- GPT-4.1 mini is listed as deprecated on the OpenAI pricing page. Do not design around it. GPT-6 Luna is the low-cost current model on that page. **Fact**
- Keep a monthly AI budget per user so a heavy user cannot create an unbounded bill. **[Hypothesis]** on the right cap; the need for a cap is a design requirement.

## 8. Security and privacy

This section is a technical checklist. It is not legal advice. KVKK, GDPR, UK GDPR, health-data classification, and cross-border transfer need professional review before launch in Turkey, the EU, or the UK.

| Topic | Obligation or control | Tag |
| --- | --- | --- |
| KVKK | The opened page is an English translation of Law No. 6698. The page says the Turkish text applies if the meanings differ. Article 9, amended on 2 March 2024, allows a transfer abroad when an Article 5 or 6 condition is met and there is an adequacy decision, or when an appropriate safeguard such as a Board-published standard contract is in place, or under a narrow incidental exception. A standard contract must be notified to the Authority within five business days of signature. | Fact. https://www.kvkk.gov.tr/Icerik/6649/Personal-Data-Protection-Law |
| GDPR | Applies to EU users. Access, erasure, and portability are data-subject rights. | Fact. https://gdpr-info.eu/art-15-gdpr/, https://gdpr-info.eu/art-17-gdpr/, https://gdpr-info.eu/art-20-gdpr/ |
| Special-category data | Health data is special-category data under GDPR Article 9 and generally prohibited unless an exception such as explicit consent applies. Medication, cycle, or diagnosis habits can fall here. | Fact for the rule. Whether a given habit is health data needs legal review |
| Data minimization | Collect account email only if sync or purchase requires it. Do not collect contacts, precise location, or health records for the MVP | Design requirement |
| Encryption in transit | TLS for all API traffic | Design requirement |
| Encryption at rest | Use the platform database encryption and OS file protection. Do not claim end-to-end encryption unless the server cannot read planner content | Design requirement. End-to-end encryption is not recommended for MVP because sync, support, and AI would all change |
| Account deletion | App Store Guideline 5.1.1(v): apps that support account creation must let people initiate account deletion in the app. Google Play requires an in-app path and a web deletion link, and deletion must remove associated user data | Fact. https://developer.apple.com/help/app-review/guideline-reference/5-1-1-account-deletion/ and https://support.google.com/googleplay/android-developer/answer/13327111 |
| Data export | Provide a machine-readable export of the user’s planner data | Design requirement aligned with GDPR portability where that right applies |
| Analytics and consent | Analytics off until consent where consent is required. No planner titles in analytics events | Design requirement |
| Secure authentication | Sign in with Apple and Google. Store tokens in the platform keystore. If Sign in with Apple is used, revoke tokens on account deletion | Fact for Apple’s deletion technote TN3194 |
| Calendar and activity data | Treat event titles, locations, and notes as sensitive. Calendar permission is requested only when the user turns import on | Design requirement |
| AI processors | An AI vendor is a processor or sub-processor. The privacy notice and transfer review must include it | Needs professional review |
| Children | If the app is offered to children, store rules and consent rules change. MVP should be 18+ or follow the store’s age rules after legal review | Needs professional review |

## 9. Recommended architecture

```mermaid
flowchart TB
  subgraph device [iOS and Android app]
    UI[Day timeline, habits, week view]
    Domain[Planner domain: items, recurrence, completion]
    Local[(SQLite source of truth)]
    Notify[Local reminder scheduler]
    Native[Native bridge: AlarmKit, exact alarms, widgets, calendar read]
    Outbox[Sync outbox]
    UI --> Domain
    Domain --> Local
    Domain --> Notify
    Notify --> Native
    Domain --> Outbox
  end

  subgraph cloud [MVP cloud]
    Auth[Supabase Auth]
    DB[(Supabase Postgres)]
    Fn[Edge functions: AI proxy, deletion, export]
    Push[FCM and APNs]
  end

  Outbox --> Auth
  Outbox --> DB
  Fn --> DB
  Fn --> Push
  Push --> device
  AI[Optional AI provider] --> Fn
```

Client modules:

- Timeline and week UI
- Domain rules for recurrence, streaks, and reschedule
- Local database and migrations
- Reminder scheduler
- Sync client
- Optional AI client that calls the app’s own function, never the model vendor directly from the phone

### 9.1 Performance and reliability budgets

No device measurement exists yet. These are targets for the spike and for production monitoring. **[Estimate]**

| Budget | Target | Why |
| --- | --- | --- |
| Cold start to today’s timeline | Under 2 seconds on a mid-range phone with a local database of one year of history | The daily job fails if opening the app feels slower than opening the calendar |
| Complete a habit from the timeline | Under 300 ms from tap to visible state | Customer research asks for one-tap completion |
| Schedule the next reminder window | Finish before the app leaves the foreground after an edit | A missed reschedule is a missed reminder |
| Reminder delivery | Measured on device for permission granted, reboot, time zone change, Focus, and Doze | OS delivery is the reliability budget that matters |
| Crash-free sessions | At least 99.5% after the first public build | Target, not a measured result |
| Sync retry | Local edits remain usable while upload retries | Offline use is a core flow |

Observability: crash-free sessions, sync failure rate, reminder schedule failures, and permission-denied rate. Logs omit activity titles and notes.

Server responsibilities in MVP:

- Auth
- Per-user Postgres rows
- Export and deletion
- AI proxy, if AI is enabled
- Push for “another device changed this plan,” not for ordinary 07:00 reminders

## 10. Technical roadmap

### 10.1 MVP architecture

- Flutter app for iOS and Android
- SQLite, local reminders, notification actions
- Optional account, Supabase sync, export, deletion
- Calendar read for Google and Apple calendars
- No AI, no watch app, no two-way calendar write

### 10.2 Phases

1. **Spike, before feature work.** Schedule 70 local notifications on a current iPhone and confirm how many remain pending. Schedule an exact Android reminder, deny the permission, reboot, change time zone, and confirm recovery. Try AlarmKit on iOS 26.
2. **Offline planner.** Timeline, habits, recurrence, local reminders, stats.
3. **Account and sync.** Auth, outbox, conflict rules, export, deletion.
4. **Calendar read and widgets.**
5. **Alarm-grade reminders** after the spike.
6. **Optional AI** behind the server proxy.
7. **Custom API** only if section 6’s exit conditions are met.

### 10.3 Required services

- Apple Developer and Google Play accounts
- Supabase project
- Firebase project for FCM, and APNs key
- Crash reporting
- Optional AI vendor account, paid tier
- Status page or simple uptime check

### 10.4 Testing strategy

- Unit tests for recurrence, time zones, daylight saving, and streak rules
- Device tests on a current iPhone, an iPhone on the minimum supported iOS, a current Android phone, and one Android phone with aggressive battery optimization
- Notification tests: permission denied, Focus on, silent mode, reboot, time-zone change, 3 reminders on one item, snooze, complete from the notification
- Offline tests: airplane mode create, complete, and later sync
- Sync tests: two devices, conflicting edits, delete on one device
- Store tests: account deletion, Sign in with Apple token revocation, permission copy

### 10.5 CI/CD, monitoring, backup

- CI builds both platforms, runs unit tests, and runs a small device or emulator notification suite
- Release builds are signed in CI; store upload can stay manual for MVP
- Monitor crash-free sessions, sync failure rate, and reminder schedule failures. Do not log activity titles
- Supabase Pro includes daily backups stored for 7 days. **Fact.** Pricing page. Also take a periodic logical export of Postgres
- Device data is restored from sync or from the user’s export file

### 10.6 Expected infrastructure cost

For the recommended MVP, plan on about $25/month of Supabase Pro through 100,000 MAU, plus $0 for FCM, plus optional AI. See section 6.1. Add crash reporting and email only if those vendors charge beyond a free tier; those prices were not opened in this pass. **Estimate**

## 11. MVP technical scope

In:

- iOS and Android
- Local day and week plan
- Habits, tasks, training sessions, and imported calendar events as typed items
- Recurrence, completion, history, and basic stats
- Local reminders, snooze, postpone, and notification actions
- Offline create and complete
- Optional account sync, export, and deletion
- Calendar read

Out:

- AI
- Two-way calendar write
- Shared family editing
- Watch apps
- Alarm-grade mode until the device spike passes
- Health, mood, or medication tracking

## 12. Risks and mitigations

| Risk | Why it matters | Mitigation |
| --- | --- | --- |
| Reminders silently fail | Customer research shows missed or noisy notifications cause abandonment | Permission education, reboot reschedule, in-app warning, device test matrix |
| iOS pending-notification limit | A full week of multi-reminder items can exceed a 64-request window | Rolling schedule window; confirm the current limit on device |
| Android exact-alarm denial | New installs may not grant exact alarms | Inexact fallback, clear settings path, Play policy review before using `USE_EXACT_ALARM` |
| Promising Clock-app behavior | OS rules do not allow that promise | Separate “reminder” and “alarm” modes, with honest copy |
| Time zone and DST bugs | A daily 07:00 habit can fire at the wrong local time | Store local time plus zone; reschedule on zone change; automated tests |
| Sync conflicts | Two devices can edit the same day | Completion events, last-write-wins for other fields, visible conflict only if needed later |
| Health-like data | GDPR Article 9 and KVKK special-category rules | Keep MVP habits non-clinical; legal review before mood, meds, or cycle |
| Cross-border hosting | Turkey and EU users | Choose region and transfer terms before launch; professional review |
| AI cost and privacy | Optional feature can leak calendar text and create variable cost | Server proxy, paid tier, per-user cap, AI off by default |
| Framework notification gaps | Flutter or MAUI plugins may lag AlarmKit | Native bridge; spike before committing the schedule |
| MAUI support window | MAUI 10 support ends 2027-05-11 | If MAUI were chosen, plan upgrades. Flutter avoids that specific clock |

## 13. Claim log

| Claim | Tag | Source | Access date |
| --- | --- | --- | --- |
| Local notifications are delivered by the system even if the app is not running | Fact | https://developer.apple.com/documentation/usernotifications/scheduling-a-notification-locally-from-your-app | 2026-12-22 |
| A repeating calendar trigger is rescheduled by the system after delivery | Fact | Same page | 2026-12-22 |
| Deprecated UILocalNotification docs state a 64 pending limit | Fact | https://developer.apple.com/documentation/uikit/uilocalnotification | 2026-12-22 |
| Current UNUserNotificationCenter docs state a numeric pending limit | Unknown | The opened notification-center page does not state a number. https://developer.apple.com/documentation/usernotifications/unusernotificationcenter | 2026-12-22 |
| A developer forum post reports that only 64 pending UNUserNotificationCenter requests were retained | Community report, not an API guarantee | https://developer.apple.com/forums/tags/usernotifications | 2026-12-22 |
| Custom iOS notification sounds must be under 30 seconds | Fact | https://developer.apple.com/documentation/usernotifications/unnotificationsound | 2026-12-22 |
| Time Sensitive notifications can break through Focus if the user allows it | Fact | https://developer.apple.com/documentation/usernotifications/unnotificationinterruptionlevel/timesensitive | 2026-12-22 |
| Critical alerts need an Apple entitlement | Fact | https://developer.apple.com/documentation/usernotifications/unauthorizationoptions/criticalalert | 2026-12-22 |
| AlarmKit alarms override Focus and silent mode, and require authorization | Fact | https://developer.apple.com/documentation/alarmkit/scheduling-an-alarm-with-alarmkit | 2026-12-22 |
| Android repeating alarms are inexact since API 19 | Fact | https://developer.android.com/develop/background-work/services/alarms | 2026-12-22 |
| Android alarms are canceled on reboot and must be rescheduled | Fact | Same page and AlarmManager reference | 2026-12-22 |
| SCHEDULE_EXACT_ALARM is denied by default for many new installs on Android 14+ | Fact | https://developer.android.com/about/versions/14/changes/schedule-exact-alarms | 2026-12-22 |
| USE_EXACT_ALARM is limited to alarm, timer, or calendar use cases | Fact | https://support.google.com/googleplay/android-developer/answer/9888170 | 2026-12-22 |
| Android 13+ requires POST_NOTIFICATIONS | Fact | https://developer.android.com/develop/ui/compose/notifications/notification-permission | 2026-12-22 |
| Flutter 3.50 supports Android 24–37 and iOS 15–27 | Fact | https://docs.flutter.dev/reference/supported-platforms | 2026-12-22 |
| .NET MAUI 11 support ends 2028-05-09 | Fact | https://dotnet.microsoft.com/en-us/platform/support/policy/maui | 2026-12-22 |
| Supabase Pro starts at $25/month and includes 100,000 MAU | Fact | https://supabase.com/pricing | 2026-12-22 |
| FCM has no usage charge | Fact | https://firebase.google.com/pricing | 2026-12-22 |
| GPT-6 Luna standard price is $0.10 input and $0.50 output per 1M tokens | Fact | https://developers.openai.com/api/docs/pricing | 2026-12-22 |
| KVKK Article 9 restricts transfers abroad | Fact | https://www.kvkk.gov.tr/Icerik/6649/Personal-Data-Protection-Law | 2026-12-22 |
| Flutter is the best MVP framework for this team | Hypothesis | Comparison in section 3 | 2026-12-22 |
| Supabase Pro stays near $25/month at 100,000 MAU | Estimate | Pricing page plus assumption that compute stays within included capacity | 2026-12-22 |
| AI cost at the stated usage | Estimate | Token assumptions in section 6.1 | 2026-12-22 |

## 14. Sources

All accessed 2026-12-22.

### Project research

- `research/01-market-analysis.md` on `main`
- `research/02-competitor-analysis.md` on `main`
- `research/03-customer-research.md` on branch `cursor/customer-discovery-research-6df5`, not on `main` at the time of writing

### Apple

- https://developer.apple.com/documentation/usernotifications/unusernotificationcenter
- https://developer.apple.com/documentation/usernotifications/scheduling-a-notification-locally-from-your-app
- https://developer.apple.com/documentation/usernotifications/uncalendarnotificationtrigger
- https://developer.apple.com/documentation/usernotifications/unnotificationsound
- https://developer.apple.com/documentation/usernotifications/unnotificationinterruptionlevel
- https://developer.apple.com/documentation/usernotifications/unnotificationinterruptionlevel/timesensitive
- https://developer.apple.com/documentation/usernotifications/unauthorizationoptions/criticalalert
- https://developer.apple.com/documentation/alarmkit
- https://developer.apple.com/documentation/alarmkit/scheduling-an-alarm-with-alarmkit
- https://developer.apple.com/documentation/uikit/uilocalnotification
- https://developer.apple.com/forums/tags/usernotifications
- https://developer.apple.com/help/app-review/guideline-reference/5-1-1-account-deletion/
- https://developer.apple.com/documentation/technotes/tn3194-handling-account-deletions-and-revoking-tokens-for-sign-in-with-apple
- https://developer.apple.com/videos/play/wwdc2021/10091/

### Android and Google Play

- https://developer.android.com/develop/background-work/services/alarms
- https://developer.android.com/about/versions/14/changes/schedule-exact-alarms
- https://developer.android.com/reference/android/app/AlarmManager
- https://developer.android.com/develop/ui/compose/notifications/notification-permission
- https://developer.android.com/develop/ui/views/notifications/channels
- https://developer.android.com/develop/ui/views/notifications/build-notification
- https://support.google.com/googleplay/android-developer/answer/9888170
- https://support.google.com/googleplay/android-developer/answer/13327111

### Frameworks and backends

- https://docs.flutter.dev/reference/supported-platforms
- https://docs.flutter.dev/resources/faq
- https://reactnative.dev/
- https://reactnative.dev/docs/out-of-tree-platforms
- https://dotnet.microsoft.com/en-us/platform/support/policy/maui
- https://learn.microsoft.com/en-us/dotnet/maui/platform-integration/local-notifications
- https://supabase.com/pricing
- https://supabase.com/docs/guides/platform/billing-on-supabase
- https://firebase.google.com/pricing
- https://firebase.google.com/docs/projects/billing/firebase-pricing-plans
- https://firebase.google.com/docs/cloud-messaging/flutter/receive-messages

### AI, privacy, and law

- https://developers.openai.com/api/docs/pricing
- https://ai.google.dev/gemini-api/docs/pricing
- https://www.kvkk.gov.tr/Icerik/6649/Personal-Data-Protection-Law
- https://gdpr-info.eu/art-9-gdpr/
- https://gdpr-info.eu/art-15-gdpr/
- https://gdpr-info.eu/art-17-gdpr/
- https://gdpr-info.eu/art-20-gdpr/

## 15. Open questions

- Does the current iOS pending-notification limit remain 64 on the OS versions the MVP will support?
- Do scheduled iOS local notifications survive reboot without the app opening?
- Will Google Play accept `USE_EXACT_ALARM` for this planner, or must the app use the user-granted exact-alarm permission?
- Which Supabase region and transfer terms will be used for Turkey and EU users?
- Will the MVP include Turkey at launch?

No application code was written.
