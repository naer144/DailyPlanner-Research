# Go / no-go analysis

Prepared: 2026-12-22  
Final decision: **CONDITIONAL GO**  
This is an investment assessment. It is not approval to start implementation.

## 1. Investment decision

**CONDITIONAL GO.** Validate the narrower product. Do not build the original all-in-one app. Do not spend on paid acquisition. Do not write production application code until the validation thresholds below are met and the founder explicitly approves a build.

Why not GO:

- No interviews, prototype tests, or payment tests exist for this product.
- The category is crowded, and free calendars and reminders already cover the basic job.
- TickTick already combines tasks, habits, and calendar.
- Paid acquisition does not clear year-1 payer value on the category benchmark.
- At 100,000 monthly active users, base ARR is about USD 120,000 before salary. That is a small business, and only if the conversion assumption holds.

Why not NO-GO:

- The job is real: people forget commitments and split the day across tools.
- A paid personal-planner price band exists. TickTick, Todoist, Structured, Any.do, and Sunsama prices were rechecked or already dated on 2026-12-22.
- A specific gap remains plausible: typed items, miss recovery, and reminder strength on one day.
- The MVP is technically feasible if reminder promises stay inside platform limits.
- Lean infrastructure cost is low. Supabase Pro is USD 25/month on the pricing page opened 2026-12-22.

The condition is evidence, not optimism. If validation fails, the decision becomes change or abandon.

## 2. Scorecard

Scores are 1 to 10. They judge the narrower product, not the original all-in-one concept. A 5 is mixed. Nothing here is a measured company result.

| Dimension | Score | Why |
| --- | --- | --- |
| Market opportunity | 6 | Paid demand and smartphone reach are real. The reachable paid niche is narrow, and published TAM figures conflict. |
| Customer pain | 6 | Forgetting, noisy reminders, split tools, and paywalled basics recur in public sources. The pain is not yet confirmed in interviews with this product’s intended users. |
| Differentiation | 5 | The typed day and miss recovery are more specific than “all-in-one.” TickTick and Structured already cover large parts of the job. |
| Competitive position | 4 | Late entrant. Defaults are free. Switching cost from Calendar, Reminders, TickTick, and Todoist is high. |
| Monetization potential | 5 | A personal annual price band exists. Conversion, annual mix, and Turkey willingness to pay are unknown. |
| Technical feasibility | 8 | Local planning, local reminders, and a small Postgres backend are feasible. Alarm-grade behavior is restricted and must not be over-promised. |
| MVP feasibility | 7 | P0 scope can stay small. Reminder reliability, calendar permission, and Turkish quality are the hard parts. |
| Customer acquisition potential | 4 | Store search can be tested. US productivity install costs make paid scale unattractive until retention and conversion beat the base case. |
| Retention potential | 4 | Productivity monthly renewal is weak in RevenueCat’s panel. Adjacent lifestyle apps show high abandonment. This product has no retention data. |
| Overall business attractiveness | 5 | Attractive only as a lean, organic, founder-operated product after validation. Unattractive as a paid-growth consumer app or as an undifferentiated all-in-one. |

## 3. Risk matrix

Probability and impact are judgments: Low, Medium, or High.

| Risk | Probability | Impact | Mitigation | Early warning |
| --- | --- | --- | --- | --- |
| Competition | High | High | Do not compete as a generic planner. Sit beside the calendar. Target the join TickTick and Structured leave open. | Interview users say TickTick or Structured already does the job. |
| Differentiation | High | High | Ship typed completion and miss recovery. Measure whether people use both halves of the day. | Beta users ignore habits or ignore calendar events. |
| User retention | High | High | Free daily loop, low creation cost, no streak guilt, reminder cap. | Day-14 return below the failure threshold. |
| Subscription fatigue | High | Medium | Free basics. Annual default. Plain cancel. No lifetime sale yet. | Refunds, “another subscription” interviews, paywall views with no purchase. |
| Notification reliability | High | High | Device spike before feature work. Honest reminder copy. Reboot reschedule. Permission banner. | Missed-reminder reports, permission denial, Android exact-alarm denial. |
| App Store dependency | High | High | Follow store billing and deletion rules. Keep export. Do not depend on a policy exception for exact alarms until review accepts it. | Rejection, fee change, or exact-alarm permission denied. |
| Development cost | Medium | High | Validate first. Keep MVP to P0. Prefer founder build or a fixed small scope. | Scope adds AI, sharing, or widgets before Today works. |
| Marketing cost | High | High | Organic and store search first. Cap paid tests. | CAC above year-1 payer value. |
| Privacy and data protection | Medium | High | Minimize data. Keep health-like habits out. Legal review before Turkey, UK, and EU launch. | Calendar titles in logs, unclear consent, no deletion path. |
| AI cost | Low in MVP, Medium later | Medium | AI out of MVP. Later: server proxy, paid tier, cap. | Uncapped requests, privacy complaints, refunds after AI launch. |
| Scope creep | High | High | Written exclusion list. No shopping, bills, coaching, or AI in MVP. | New “small” features appear before beta retention is read. |
| Founder and team capacity | Medium | High | One client codebase. Supabase before a custom API. Turkish review by a fluent speaker. | Reminder bugs, store delays, and localization slip at the same time. |

## 4. Validation thresholds

These thresholds are planning rules. They are not industry standards published for this product.

### Evidence that would justify development

All of the following:

1. At least 8 of 12 interviewed people who already split calendar and habits describe a recent miss caused by that split, in their own words.
2. At least 6 of 10 prototype testers create a repeating item and recover a missed item without help.
3. A landing page in the first language tested converts at least 8% of targeted visitors to a waitlist email. This rate is a planning rule, not a measured benchmark.
4. In a switching test, at least 4 of 8 current TickTick, Structured, Calendar, or Reminders users complete one real morning on the prototype and say they would use it again the next day.
5. A price screen at the recommended annual price does not produce majority refusal among people who completed the prototype tasks.
6. The notification spike schedules, delivers, and recovers reminders on the test devices, with failures documented.

### Evidence that the idea should be changed

- People want reliable reminders and habits, and they do not want calendar events on the same screen.
- People want the day timeline, and they refuse habit tracking.
- Turkey waitlist interest is strong and US or English price reaction is weak.
- Prototype users can complete tasks, and they will not leave their current app for a morning.

Change means narrow further, for example to reminder-grade routines, or to a calendar overlay without habits. It does not mean adding AI to rescue a weak job.

### Evidence that the idea should be abandoned

Any of the following, after one honest revision of the prototype or landing page:

- Fewer than 4 of 12 interviewees have the split-tool problem.
- Most prototype testers cannot create a repeating item without help.
- Waitlist conversion stays below 3% on targeted traffic.
- Switching-test users return to their current app the same day and see no missing job.
- The notification spike cannot deliver a scheduled reminder under ordinary permission-granted conditions.
- The founder cannot fund validation and a lean MVP without a salary the model cannot support, and no smaller test remains.

## 5. Answers required by the decision

1. **Should we build this product?** Not yet. Validate first. Build the narrow MVP only if the thresholds pass.
2. **Who should be the first target customer?** An adult who already uses a phone calendar and still keeps habits, chores, or training in another tool.
3. **What is the single most important feature?** Today: one screen that shows the next personal action and lets the person complete or recover it.
4. **What should the first version look like?** iOS and Android, English and Turkish, Today / Week / Routines / You, quick create, typed items, free recurrence and one reminder, calendar read, miss recovery, optional sync.
5. **What should we avoid building?** All-in-one life admin, AI planning, household sharing, widgets, two-way calendar write, coaching, health tracking, and a paywall on recurrence or the first reminder.
6. **How much money should we invest initially?** About USD 1,500–3,000 for validation. If validation passes and the founder builds the MVP, lean first-year cash excluding salary, legal, and devices is about USD 4,600–6,100 plus the validation spend already counted in that range’s lower operating items. Legal cost is unknown. A contracted build cost is unknown until quoted. Do not fund paid growth yet.
7. **What should we validate before writing code?** The split-tool problem, prototype comprehension, switching intent, price refusal, waitlist conversion, and reminder feasibility on real devices.
8. **What would make this product successful?** Day-30 return, reliable reminders, a free loop people finish, and paid conversion from sync or stronger reminders after the day already works.
9. **What is the biggest reason it could fail?** People try it, miss a reminder or find the day no better than TickTick plus Calendar, and stop opening it within two weeks.
10. **What are the next five concrete actions?** Listed below.

## 6. Next five actions

1. Recruit 12–15 interview participants who used a calendar and a second planning tool in the last week. Include English and Turkish speakers.
2. Publish a two-language landing page with the narrower promise, a waitlist, and the recommended annual price as a stated test, not a live charge.
3. Build a clickable prototype of onboarding, Today, quick create, and miss recovery. No production app.
4. Run the prototype with 8–10 participants, including a switching task against their current calendar or planner.
5. Run the notification spike on a current iPhone and a current Android phone: permission, schedule, reboot, time zone, and Focus or Do Not Disturb. Record what the OS actually does.

If those five actions miss the failure thresholds, stop. If they pass, ask for explicit approval before any application implementation.
