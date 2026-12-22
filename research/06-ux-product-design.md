# UX research and product design strategy

Status: design specification from secondary research. No application code. No visual mockups were produced. Wireframes below are Markdown and Mermaid descriptions only.

Prepared: 2026-12-22  
Inputs: `research/01-market-analysis.md`, `research/02-competitor-analysis.md`, `research/03-customer-research.md`  
Skills used: `mobile-ux-research` for evidence limits and journey design; `mobile-product-strategy` for MVP scope and non-goals. Competitor surfaces are taken from the competitor brief. This file does not resize the market or lock a price.

Claim tags:

- **Fact:** cited from an opened research brief or an opened guideline page.
- **Estimate:** a planning figure with its basis stated.
- **Hypothesis:** a design recommendation that still needs a usability test.

No interviews, diary studies, or prototype sessions were run for this brief. Personas, flows, and layout choices are hypotheses grounded in the secondary evidence named beside them.

## Research question and method

**Question.** For adults who already keep a phone calendar, habits, chores, or training, how should an iOS and Android planner present today, create an activity, and recover a miss, so the day stays usable without a long setup?

**Decision this brief informs.** Navigation, Today layout, creation flow, habit rules, reminder policy, and MVP scope.

**Method.** Secondary synthesis of the three research briefs, plus guideline and locale pages opened on 2026-12-22. Generative evidence is what people already reported about current tools. Evaluative evidence does not yet exist: no prototype was tested.

**What this method cannot prove.** Store reviews and Reddit comments are anecdotal. They show language and complaints. They do not measure task success. Guideline checks show requirements. They do not show that this design meets them.

## Current journey, from secondary evidence

People currently split the day across a calendar, a reminder or task app, a habit or cleaning app, and phone alarms. **Fact:** customer research records requests for one place, and also records users who say combo apps compromise one side.

| Moment | Current workaround | Failure already reported |
| --- | --- | --- |
| Morning start | Open calendar, then a habit app, then remember chores | Forgetting the habit, the water, or the tracker itself |
| During work or study | Calendar alerts mixed with other notifications | Meeting alerts buried; people silence apps |
| Habit or care task | Clock-time reminder | Fixed times fail when sleep moves; people want time since last done |
| Missed chore | List stays overdue, or the task disappears | Users ask for unfinished household tasks to move to the next day |
| After a miss | Streak break, red marks | Guilt, then giving up on the planner |
| Setup | Multi-field habit forms | Creation costs more than the habit |

Severity for design, based on how often the customer brief found the problem across independent sources:

1. Forgetting, and reminders that are either noise or missing. High.
2. Setup and logging heavier than the action. High.
3. Split tools for calendar, habits, chores, and sport. High as a request; some users still prefer separate apps.
4. Paywalled recurrence or reminders. High for abandonment.
5. Streak guilt and yes/no completion. Repeated anecdote.

## Executive summary

The product job is to help one person see today, remember the next action, and finish it, without turning planning into a second job. **Fact:** customer research found repeated complaints about forgetting habits, ignoring noisy reminders, abandoning complicated setup, splitting calendars from habits, and hitting paywalls on recurrence. **Fact:** competitor research found the pieces of the job in separate products, and found that the joins break: Structured owns a day timeline and has no habit tracking; TickTick has habits as a module; Routinery runs timed routines and is thin on professional work; Google Calendar and Apple Reminders remain the default time tools.

**Hypothesis:** the default experience should be one Today screen that shows timed items in order, untimed items in an Anytime band, and calendar events read from the calendar the person already uses. Creation should save from a name and a time. Duration, notes, extra reminders, and templates stay behind one optional step. Progress should show weekly completion. A broken-streak warning should stay off unless the person turns it on.

MVP serves six personas with one day surface. Household sharing, sports-league import, watch apps, and AI day-planning stay after launch. The free tier must be able to run the daily loop: create, repeat, remind, complete, snooze, and reschedule. **Fact:** customer research records paywall anger when repeating a habit or keeping a reminder sits behind payment.

Primary platforms for this design: iOS and Android phones, English and Turkish. The design recommendations are untested until the validation plan in section 10 is run.

## 1. Target personas

These six personas match the requested audience. The names are fictional labels for design sketches. They are mapped to evidence already collected, and they are not validated segments. Customer research left the commercial beachhead open. Market research’s beachhead note, still a hypothesis, named working adults and students who already live on a phone calendar. This UX brief designs one day surface that those six jobs can share. It does not lock the commercial beachhead.

Willingness-to-pay notes reuse the customer brief. They describe observed payment behavior in existing apps. They do not prove this product can charge.

### 1.1 Busy professional — Deniz

Evidence base: customer Persona C; market segment “time-pressed working adults”; competitor finding that work tools already own deadlines and calendars.

- **Main goals:** see meetings and deadlines, protect a short personal routine, and leave work without a pile of forgotten follow-ups.
- **Daily problems:** notification clutter hides the meeting alert; tasks do not sit on the calendar; deep work eats the lead time. **Fact:** r/productivity thread, 2023-01-21, “Keep missing meetings because of notification clutter.”
- **Current tools:** Google Calendar or Outlook, Todoist or TickTick, phone alarms.
- **Frustrations:** reminders locked behind Pro; a second app for habits; combo apps whose habit side is plain. **Fact:** r/ProductivityApps, u/userreaddit, 2026-10-01, on TickTick habits: “their habits section is so plain.”
- **Most valuable features:** calendar events on Today, a harder reminder only for meetings, fast capture of a follow-up, and a day that still shows water or a walk.
- **Likely willingness to pay:** stronger when the tool holds work deadlines. **Fact:** Todoist App Store reviewer Laura JD said the paid version was worth it for additional projects and deadlines. Todoist Pro was $6.99/month or $59.99/year on the US App Store on 2026-12-22.

### 1.2 Remote or hybrid worker — Ayşe

Evidence base: market analysis, Gallup hybrid-work reading of 54% of US remote-capable employees in August 2026; customer finding that people lose track of time while working. Ayşe overlaps Deniz and is kept separate because the day boundary moves between home and office.

- **Main goals:** mark the start and end of work, keep breaks and a walk, and stop home chores from colliding with calls.
- **Daily problems:** the workday has no commute cue; focus blocks get eaten; personal reminders fire during calls and then get silenced for the rest of the day. **Fact:** r/ADHD, u/LateReveal, 2025-07-14: “I set most of my apps to silent because most apps will spam the hell out of you.”
- **Current tools:** calendar, Slack or email, a timer, Apple Reminders.
- **Frustrations:** one notification policy for every item; no quiet hours that still let a meeting through; planning tools that assume a fixed office day.
- **Most valuable features:** quiet hours with an exception for items marked Important, a break or walk as a timed block, and snooze that offers “after this meeting.”
- **Likely willingness to pay:** moderate. Payment is more likely for calendar connection and reliable reminders than for coaching. **Hypothesis.**

### 1.3 Person building healthy habits — Mert

Evidence base: customer Persona A; water, hygiene, and ADHD threads; JMIR abandonment findings.

- **Main goals:** drink water, take medicine, brush teeth, and keep a short morning sequence on irregular days.
- **Daily problems:** the routine lasts a few days and then disappears; fixed clock times fail when sleep moves; reminders become noise. **Fact:** r/adhdwomen, u/verypracticalside, 2024-09-21: clock-time brushing “does **not** work for me,” and the useful view is “how long it's been since I last showered.”
- **Current tools:** WaterMinder, Finch, Routinery, Streaks, phone alarms, a partner.
- **Frustrations:** streak guilt, all-or-nothing checkmarks, and a tracker that becomes another habit to remember. **Fact, anecdotal:** r/selfimprovement, u/softlivi, 2026-10-08: “using a habit tracker just feels like another habit I need to keep track of... And I get annoyed at reminders unfortunately and if I don't have reminders I forget about the app.”
- **Most valuable features:** Anytime habits, time-since-last-done for care tasks, reminders only when behind, partial completion, and a skip that does not shame.
- **Likely willingness to pay:** mixed. Some pay for watch logging or a routine player. Some stay on free tools. **Fact:** customer research, Persona A.

### 1.4 Student — Elif

Evidence base: market segment “students and early-career adults”; Technium 2025 survey of 105 undergraduates, treated as directional.

- **Main goals:** see classes and deadlines, study in blocks, and keep sleep, meals, and a short workout from disappearing in exam weeks.
- **Daily problems:** plans live in screenshots, notes, and memory; a planner that needs a long setup loses to the deadline. **Fact:** Technium reported that among students who stopped lifestyle apps, 52.2% forgot or lost interest and 34.8% cited ads or paywalls. Limit: small sample, lifestyle apps.
- **Current tools:** phone calendar, notes, screenshots, messaging.
- **Frustrations:** price, setup, and apps that assume a salaried workday.
- **Most valuable features:** free recurrence, a week view of deadlines, templates for “study block,” and a Today screen that works with three items.
- **Likely willingness to pay:** low. **Fact:** market research lists price sensitivity and “free tools are good enough” as the adoption barrier. A usable free tier matters more than a student discount story.

### 1.5 Fitness-oriented user — Can

Evidence base: competitor gap “sports that are flexible without losing the week”; customer request for partial credit.

- **Main goals:** train three times this week, move a session when work runs late, and still see the session beside the rest of the day.
- **Daily problems:** a fixed 18:00 gym habit fails when a meeting moves; missing the slot looks like a failed habit; a training log is more than this job needs.
- **Current tools:** calendar event, habit app, watch, notes.
- **Frustrations:** streak reset after a moved session; no weekly target; sport treated as either a rigid habit or a calendar event with no completion. **Fact:** r/productivity, u/Broad-Collection-149, 2025-11-29: “I hate when apps don't let you log ‘partial’ wins.”
- **Most valuable features:** a timed session with duration, a weekly target such as 3 sessions, reschedule inside the week, and partial credit for a shorter session.
- **Likely willingness to pay:** unproven for a personal planner. People already pay for specialist fitness apps. **Hypothesis:** they pay here only if moving a session is easier than keeping a separate habit app.

### 1.6 Household and personal responsibilities — Selin

Evidence base: customer Persona B; Tody and Sweepy reviews; r/CleaningTips thread.

- **Main goals:** keep cleaning, laundry, pet care, and irregular home tasks from living only in one person’s head.
- **Daily problems:** a burst of chores, then forgetting; tasks that vanish instead of rolling forward; no “last done” view. **Fact:** Sweepy Play review, Alexis Johnson, 2026-10-29: the app helps because it shows when a chore was last done, and “i tend to forget things.”
- **Current tools:** Tody, Sweepy, Todoist, Apple Reminders, paper charts.
- **Frustrations:** setup of rooms and intervals; tasks that vanish instead of rolling forward; household members who do not share the list. **Fact:** customer research, Persona B, from the r/CleaningTips thread and Tody and Sweepy reviews.
- **Most valuable features:** interval chores, rollover, time since last done, and a personal list that can later be shared.
- **Likely willingness to pay:** visible for household sync. **Fact:** Tody Play review, Vera H., 2026-12-19, called premium worth it for multi-person sync. Tody’s pricing page on 2026-12-22 listed Premium at $9.99/year and household sync at $25, $40, or $80/year. Sharing itself is after MVP.

### Design implication across personas

**Hypothesis:** one Today surface can serve all six if item type changes the completion rule. A meeting is done when it ends or is marked done. A habit can be done, partial, or skipped. A chore can roll. A training session can move inside the week. A student deadline stays visible until done. The first session should work for Mert or Elif with three items, and still hold Deniz’s meetings.

Sports-parent schedule import is a real adjacent job in customer research. It is outside these six personas and stays after launch, because the league app often owns the source schedule.

## 2. Information architecture

### 2.1 Options considered

| Structure | What it does well | Why it fails this job |
| --- | --- | --- |
| Today, Calendar, Habits, Statistics, Profile | Matches common planner menus | Five tabs split the day. Habits become a second place to look. Statistics as a tab rewards checking scores over doing the day. |
| Today, Calendar, Tasks, Habits | Familiar to TickTick users | Recreates the module split users already complain about. |
| Today only, everything else in menus | Very small | Week planning and reminder settings become hard to find. |
| Today, Week, Routines, You | Day first, week second, repeats in one library, settings out of the way | Requires Routines to stay a library, with completion still happening on Today. |

### 2.2 Recommended navigation

Four tabs. A persistent Add button sits in the thumb zone on every tab.

| Place | Role | Why |
| --- | --- | --- |
| **Today** | Default tab and home | The job is today’s next action. |
| **Week** | Second tab | Deadlines, training targets, and calendar shape need a week. Month view is a control inside Week. |
| **Routines** | Third tab | Library of habits, chores, templates, and weekly targets. Completion still happens on Today. |
| **You** | Fourth tab | Language, time format, quiet hours, calendar connections, notification defaults, appearance. |
| **Add** | Button, not a tab | Creation must be reachable in one tap from Today. |
| **Statistics** | Section inside Routines and a weekly review card | A dedicated stats tab adds a place to visit without helping the morning. |
| **Activity detail** | Secondary screen | Notes, reminder list, history, edit, delete. |
| **Inbox** | Secondary, from Today | Captured items with no day yet. Hidden when empty. |

```mermaid
flowchart TD
  App[App open] --> Today[Today tab]
  Today --> Week[Week tab]
  Today --> Routines[Routines tab]
  Today --> You[You tab]
  Today --> Add[Add button]
  Today --> Detail[Activity detail]
  Today --> Inbox[Inbox]
  Week --> Detail
  Routines --> Detail
  Routines --> Progress[Progress section]
  You --> Notify[Notification settings]
  You --> Calendar[Calendar connections]
  Add --> Quick[Quick create sheet]
  Quick --> Detail
```

### 2.3 Object model the screens share

Every planned thing is an **activity** with a type:

| Type | Examples | Completion rule | Default reminder |
| --- | --- | --- | --- |
| Event | Meeting, class, appointment | Done, or left as calendar context | Important |
| Task | Send the form, buy soap | Done, or move | Standard if timed |
| Habit | Water, brush teeth, read | Done, partial, or skip | Quiet, or only if behind |
| Chore | Clean bathroom, water plants | Done, or roll to the next day | Quiet |
| Session | Gym, run, yoga, walk | Done, partial, or move inside the week | Standard |
| Routine | Morning sequence of steps | Each step completes on its own | One reminder for the routine |

**Hypothesis:** showing the type as a short label is enough. Separate apps-inside-the-app would recreate the split.

### 2.4 What stays off the tab bar

Search, templates, statistics, notification history, and account. These are reached from the tab that owns them. Profile is a section of You.

## 3. Core user flows

Each flow is written for the fewest taps that still leave a recoverable result. Times are design targets for later testing.

### 3.1 First launch and onboarding

Goal: reach a Today screen with one real activity before any account wall.

1. Language follows the phone. The first screen offers English or Türkçe and continues.
2. One sentence states the job: see today and get reminded. No feature carousel.
3. Ask what today needs, with multi-select chips: Water, Medicine, Work, Study, Training, Home, Something else.
4. For each chosen chip, offer one starter the person can accept or skip. Example: Water, Anytime, remind only if behind by evening.
5. Show Today with those starters already on it.
6. After the first completion, ask for notification permission, with a plain reason tied to the item just created.
7. Calendar connection is offered after Today is useful, as “Show my calendar events here.” Skipping leaves the app usable.
8. Account creation waits until the person wants sync or a second device.

```mermaid
flowchart TD
  Launch[First launch] --> Lang[Confirm language]
  Lang --> Job[Pick what today needs]
  Job --> Starters[Accept or skip starter activities]
  Starters --> Today[Today with real items]
  Today --> Done[Complete one item]
  Done --> Perm[Notification permission with a reason]
  Perm --> Cal[Optional calendar connection]
  Cal --> Sync[Optional account for sync]
```

**Hypothesis:** permission after the first completion beats permission on the splash screen, because the person has seen why a reminder exists. Test this.

Skip paths: every onboarding step except language can be skipped. An empty Today is allowed.

### 3.2 Creating the first activity

1. Tap Add.
2. Type a name. The keyboard is already open.
3. Choose Today, a time, or Anytime. Default is Today, Anytime.
4. Tap Save.

Target: name, Save, under 10 seconds for an untimed task. **Hypothesis.**

### 3.3 Creating a recurring habit

1. Add, type “Brush teeth.”
2. Tap Repeat. Default suggestion is Every day.
3. Save.

The item appears on Today in Anytime unless a time was set. Streak display stays off. Weekly progress starts after the first completion.

### 3.4 Setting multiple reminders

1. Open the activity.
2. Reminders shows the default one.
3. Add reminder offers: at time, 10 minutes before, 1 hour before, or a custom time.
4. Each reminder can be Standard or Important.
5. A habit can add “Only if not done by” with a time.

Cap in MVP: three reminders per activity. **Hypothesis:** more than three recreates notification fatigue. The cap is a testable default.

### 3.5 Viewing today’s schedule

1. Open the app. Today is already selected.
2. The Now line sits at the current time.
3. Timed items appear in order. Anytime items sit in a band above or below, depending on whether they are still open.
4. Calendar events appear in time order, visually marked as calendar events.
5. Tap an item to complete, or open it for detail.

### 3.6 Completing an activity

1. Tap the check control on the row. One tap marks Done.
2. Undo stays available on the completed row. A timed toast may also appear, and it is not the only way to reverse the action. Apple’s accessibility guidance asks apps to avoid relying on controls that disappear on a timer.
3. For a habit or session, a second tap on the row opens Partial and Skip. The first tap still means Done, so the common case stays one tap.

Completion from the notification uses the same Done action.

### 3.7 Snoozing or postponing

Snooze moves the reminder. Postpone moves the activity.

1. On the notification: Snooze 10 minutes, Snooze 1 hour, or open the app.
2. On the row, swipe or open the overflow: Later today, This evening, Tomorrow, Pick a time.
3. The row shows the new time. The original plan stays in history.

Postpone of a habit does not count as Done. It also does not break a weekly target by itself.

### 3.8 Rescheduling a missed activity

A timed item becomes Missed when its time passes and it is still open. It stays on Today until the person acts.

1. Missed row shows Move, Skip, and Done.
2. Move offers the next free gap, Tomorrow, or a picked time.
3. A chore can Roll to tomorrow, which keeps one open instance.
4. A habit miss stays a miss for that day. Tomorrow’s instance is separate.
5. A training session can Move inside this week and still count toward the weekly target if it is completed.

```mermaid
flowchart TD
  Due[Timed item reaches its time] --> Open{Still open?}
  Open -->|No| Done[Completed]
  Open -->|Yes| Missed[Marked missed, still visible]
  Missed --> Move[Move to a new time]
  Missed --> Skip[Skip this instance]
  Missed --> Finish[Mark done late]
  Move --> Week{Session with weekly target?}
  Week -->|Yes| Count[Counts if completed inside the week]
  Week -->|No| NewTime[Shows at the new time]
```

### 3.9 Creating a weekly routine

1. Routines, New routine.
2. Name the routine, for example Weekday morning.
3. Add steps in order: water, medicine, stretch. Each step is an activity.
4. Choose days and an optional start time.
5. Save. Today shows one routine row that opens into steps.

MVP routine playback is a checklist with an optional timer per step. Guided full-screen playback can wait. **Fact:** Routinery reviews praise “hit play” routine execution. **Hypothesis:** a checklist captures most of that value without a second interaction model.

### 3.10 Reviewing progress and statistics

1. Routines shows each habit’s week: “3 of 5 days” or “2 of 3 sessions.”
2. A weekly review card appears on Sunday evening or Monday morning, and can be dismissed.
3. The card shows completed, skipped, and moved. It uses no red failure state.
4. Deeper charts are after launch.

```mermaid
flowchart LR
  Today[Today completion] --> WeekCount[Weekly count]
  WeekCount --> Review[Optional weekly review]
  Review --> Adjust[Adjust target or reminder]
```

## 4. Daily planning experience: Today

### 4.1 Layout options

| Layout | Strength | Weakness for this job |
| --- | --- | --- |
| Timeline | Shows when the day is full and where a gap is | Weak for Anytime habits and untimed chores; dense on a small phone |
| List | Fast to scan and check off | Hides time conflicts and the shape of the day |
| Calendar grid | Familiar to calendar users | Poor for habits, partial completion, and one-handed checking |
| Hybrid day list | Time order plus an Anytime band, with check controls | Needs a clear Now line so it still reads as a day |

**Recommendation:** hybrid day list as the default. **Hypothesis:** it keeps clock time, duration, and a Now line, which competitor research lists as day-view parity, and it keeps habit check-off on the same screen. A denser timeline remains available after launch if tests show people miss gaps.

### 4.2 Today specification

```text
Today                                    Tue 22 Dec
[ 4 of 7 done ]                          [ Week ]

NOW  14:10
------------------------------------------------
Anytime
[ ] Drink water          last done 3h ago
[ ] Brush teeth          morning
[x] Medicine

14:00  Team meeting          calendar     !
15:30  Study block           45 min
18:00  Gym                   session      Move

Missed
09:00  Send form             Move  Skip  Done

[ Add ]
Today    Week    Routines    You
```

This is a content wireframe. It is not a visual mockup.

Rules:

- **Time-blocking:** a timed item with a duration draws its length as text, “45 min,” and occupies order on the list. Drag to change time is allowed. Drag is never the only way to reschedule.
- **All-day and Anytime:** untimed items stay in the Anytime band. They do not pretend to start at midnight.
- **Overlaps:** two timed items that overlap both stay visible, with a short “Overlaps” label. The app does not auto-move a meeting.
- **Completed:** completed items collapse into a “Done” group at the bottom. The group can be expanded. Undo remains available from the item.
- **Missed:** missed timed items stay visible until moved, skipped, or completed. The row shows the word Missed together with Move, Skip, and Done.
- **Upcoming reminders:** the next reminder time appears on the row only when it differs from the item time.
- **Quick actions:** check, and a row overflow for Move, Skip, and Edit. Swipe can complete. A button alternative is always present.
- **Empty state:** “Nothing planned yet.” One button, Add. A second line offers starter chips. No illustration that blocks the button.
- **Progress:** “4 of 7 done” counts today’s planned items. Skipped items leave the denominator. The indicator is text first. A bar may accompany the text. Color is not the only signal.

Calendar events are readable on Today in MVP. Editing a calendar event inside this app is after launch. **Fact:** competitor research treats calendar import as parity, and customer research records frustration when switching between a planner and Google Calendar.

### 4.3 Why this default

People open a planner to answer “what is next?” A list answers that with one thumb. Time order answers “what collides?” The Anytime band keeps water and chores from being forced onto a clock, which customer research shows fails for irregular sleep. Collapsed completed items keep the remaining day short.

## 5. Activity creation

### 5.1 Progressive disclosure

The first sheet shows only:

- Name
- When: Today, time, or Anytime
- Repeat: Off, Daily, Weekdays, Weekly, Custom
- Save

One row, More options, reveals:

- Type, defaulting from the name when the guess is obvious, otherwise Task
- Duration
- Category
- Reminders
- Notes
- Template

**Fact, anecdotal:** r/selfimprovement, u/Any-Plankton-1246, 2026-10-08: “I don’t want to input a million things to start tracking something.” Customer research treats fast creation with optional detail as a repeated request. Whether this sheet is fast enough is a usability question.

All fields stay available. They are hidden until asked for. Save never requires category, duration, notes, or a reminder.

### 5.2 Field behavior

| Field | Default | Notes |
| --- | --- | --- |
| Name | Empty, focused | Required |
| Category | Inferred, editable | Work, Study, Health, Home, Training, Personal |
| Date and time | Today, Anytime | Locale format |
| Duration | None | Optional; sessions suggest 45 minutes |
| Recurrence | Off | Daily and weekdays available on the free tier |
| Reminders | One standard reminder if a time exists; none if Anytime | User can remove it |
| Notes | Empty | Optional |
| Templates | Offered under the name field after the first character | Water, Medicine, Study block, Gym, Clean |

### 5.3 Natural-language entry

The name field also accepts a sentence. Examples:

- English: “Every weekday at 08:00 remind me to drink water.”
- Turkish: “Her hafta içi 08:00’de su içmemi hatırlat.”

After parsing, the sheet shows the interpreted chips: Drink water, Weekdays, 08:00, Reminder on. The person confirms or edits before Save. A failed parse leaves the text as the name and asks for time with the normal controls.

**Hypothesis:** natural language speeds repeat users and confuses first-time users if the parse is silent. Confirmation chips are required. Turkish parsing needs its own test set. This is optional assistance, and the form remains the reliable path.

AI day-planning, which rearranges the day, is experimental and out of MVP. **Fact:** market research lists “That AI daily planning improves retention enough to offset AI churn” among claims it would not treat as established. **Fact:** competitor research treats AI day planning as a weak lead claim, because several competitors already expose AI or auto-planning.

### 5.4 Speed without losing flexibility

- Save is always visible.
- Repeat is one tap from the first sheet.
- Templates fill the form and still require Save.
- Editing later can add every advanced field.
- The last-used reminder default is remembered per type.

## 6. Habit and routine experience

### 6.1 Habit creation

A habit is an activity with Repeat on. Creation uses the same sheet. Extra habit choices, all optional:

- Target: every scheduled day, or a weekly count
- Completion: yes/no, or an amount such as glasses of water
- Show time since last done

### 6.2 Daily completion

Today is the completion surface. Routines is the library. One tap completes. Partial records a smaller amount or a shorter session. Skip records an intentional skip and removes the item from today’s remaining count.

### 6.3 Streaks

Default progress is a weekly count. A streak can be turned on per habit. The default streak rule, if enabled, survives one skip and does not reset because a session moved inside its window.

**Fact:** users describe broken-streak alerts and red X marks as guilt. r/productivity, u/MacaroonEqual7965: “I don't need my phone being disappointed in me too.”

No notification announces a broken streak.

### 6.4 Weekly targets

Training and reading can use “3 times this week” without a fixed weekday. Today shows the session on the days the person placed it, plus the remaining count: “1 of 3 this week.”

### 6.5 Flexible routines

A routine is an ordered set of steps. Steps can be reordered. A step can be skipped without failing the routine. If the morning starts late, the routine can start now. Clock time is optional.

### 6.6 Missed-day handling

| Type | After a miss |
| --- | --- |
| Habit | Day stays missed. Next scheduled day is a new instance. |
| Chore | Offers roll forward once, so the chore stays visible. |
| Task | Stays missed until moved or done. |
| Session | Can move inside the week. |
| Event | Stays as calendar history. |

A missed habit does not silently become tomorrow’s completed work. A chore may roll, because customer research asked for unfinished household tasks to move ahead.

### 6.7 Progress visualization

- Today: count of done items.
- Habit row: weekly count, and time since last done when that display is on.
- Weekly review: completed, skipped, moved.
- No public leaderboard. No pet that gets sick. Those patterns are outside the evidence for this job and add guilt or game systems the brief does not need.

## 7. Notification UX

### 7.1 Wording

Notifications name the action and the time. They do not scold.

| Situation | English | Turkish |
| --- | --- | --- |
| Standard | Time to drink water | Su içme zamanı |
| Before a meeting | Team meeting in 10 minutes | Ekip toplantısı 10 dakika sonra |
| Only if behind | You planned water for this afternoon | Öğleden sonra için su planlamıştın |
| Missed, one follow-up | Send form is still open | Formu gönder hâlâ açık |

The missed follow-up fires once. It does not repeat every hour.

### 7.2 Actions

Every actionable notification offers:

- Done
- Snooze
- Open

Snooze choices: 10 minutes, 1 hour, this evening. Postpone to tomorrow lives in the app, so a lock-screen tap cannot hide a missed item without a trace.

### 7.3 Strength

| Level | Use | Behavior |
| --- | --- | --- |
| Quiet | Habits and chores | Appears in the notification list. No sound by default. |
| Standard | Timed tasks and sessions | Sound follows the phone setting. |
| Important | Meetings, medicine, departure | Louder, and eligible for a repeated alert if the person enables repeat. |

**Fact, anecdotal:** r/adhdwomen, u/AckshullyNo, 2025-11-19, said WaterMinder helped because it sends reminders only when the person is behind. **Fact, anecdotal:** the 2023-01-21 r/productivity thread asked for harder notifications on calendar meetings. **Fact:** competitor research treats alarm-grade reminders as a reliability bar set by Apple Reminders and TickTick. MVP ships Important as a stronger notification. A true alarm that breaks through silent mode is a platform capability to confirm in architecture, and it stays a later item until that confirmation exists.

### 7.4 Repeated reminders

Important items may repeat up to 3 times, 5 minutes apart, until Done or Snooze. The person can turn repeat off. Habits do not repeat unless the person enables it.

### 7.5 Quiet hours

Default quiet hours follow a common night window and are editable. During quiet hours, Quiet and Standard notifications wait until the window ends. Important notifications still arrive. The person can allow a specific habit through quiet hours.

### 7.6 Settings and fatigue controls

You > Notifications contains:

- Quiet hours
- Default strength by type
- Maximum notifications per day, default 12, editable
- Batch Anytime habits into one morning and one evening reminder
- Per-activity overrides

When the daily cap is reached, remaining Quiet items wait for the batch. Important items still send.

**Fact:** annoying notifications are a named abandonment reason in the JMIR 2024 scoping review, and store reviews complain about insight notifications that cannot be turned off. The product sends reminders for the person’s activities. It does not send tips, streak warnings, or upgrade prompts as notifications.

### 7.7 Permission and failure

If permission is denied, Today shows a single banner: reminders are off, with a button to settings. The banner can be dismissed for the day. **Fact:** customer research records a Structured user who stopped trusting the app after notifications silently stopped.

## 8. Accessibility and localization

### 8.1 Turkish and English

- Full interface strings in English and Turkish.
- Language can follow the phone or be set in You.
- Natural-language examples and notification copy are written in both languages.
- Turkish strings are reviewed by a fluent speaker before release. This brief does not claim that review has happened.

### 8.2 Date and time

**Fact:** Unicode CLDR Turkish date charts show the numeric date 13.1.2012, the long date 13 Ocak 2012, and the time 20:45. Monday is Pazartesi. The same chart was not used here as proof of the first day of the week.

- Turkish default: 22.12.2026 and 14:10. Week start follows the device, with an override in You.
- English default: follow the phone locale. US English commonly uses month/day and 12-hour time; UK English commonly uses day/month. The app follows the device locale.
- You offers a 12/24-hour override and a week-start override.
- Natural language accepts both “8:00” and “08:00”, and Turkish day words such as “yarın” and “hafta içi.”

### 8.3 Accessibility

**Fact:** WCAG 2.2 contrast minimum is 4.5:1 for normal text and 3:1 for large text. **Fact:** Apple’s accessibility guidance uses 4.5:1 for text up to 17 pt, and says iOS controls should meet a 44×44 pt default size. **Fact:** Material Design recommends touch targets of at least 48×48 dp. **Fact:** Apple asks apps to support text enlargement of at least 200 percent, and to convey information with more than color.

Design rules:

- Body text contrast at least 4.5:1 in light and dark mode.
- Status uses text or an icon plus color. Missed is a word.
- Check controls and tab items meet 44 pt on iOS and 48 dp on Android.
- Dynamic Type and Android font scaling up to 200 percent. Rows grow. Text does not clip.
- VoiceOver and TalkBack order follows visual order: time, name, status, actions.
- Every swipe action has a visible button.
- Reduce Motion replaces celebratory animation with a static confirmation.
- Dark mode is a first-class theme, including the timeline and notification settings.

### 8.4 One-handed use

- Add, Done, and tab bar sit in the lower half.
- Today can be completed without opening detail.
- Destructive actions require a confirm.
- Primary actions stay reachable when the keyboard is open on the create sheet.

## 9. MVP versus later features

### Must-have for MVP

| Feature | Why it is required |
| --- | --- |
| Today hybrid day list | The daily job |
| Quick create with progressive options | Creation friction is a repeated complaint |
| Recurrence, including weekdays, on the free tier | Paywalled repeat is a documented complaint |
| Habits, tasks, chores, sessions, and events as types | The combined day |
| One-tap complete, partial, skip, undo | Flexible completion was requested |
| Snooze, postpone, reschedule, chore rollover | Missed items otherwise pile up or vanish |
| Multiple reminders, quiet hours, strength levels, daily cap | Notification fatigue and missing alerts |
| Calendar read for Google and Apple | People already keep time there |
| Cross-device sync, with account creation after the first useful session | Competitor research lists sync as parity |
| Weekly targets and non-guilt progress | Fitness and habit personas |
| English and Turkish, locale dates, 12/24-hour | Named launch languages |
| Dark mode, font scaling, screen-reader labels | Accessibility baseline |
| Free core loop | Payment evidence says basics behind a paywall cause abandonment |

### Important after launch

| Feature | Why it waits |
| --- | --- |
| Two-way calendar write | Read-only import solves the first switching problem |
| Home-screen widgets and watch completion | Requested, and secondary to a reliable Today screen |
| Household sharing | Payment evidence exists, and multi-user setup is a known barrier |
| Guided routine playback with timers | Checklist covers the first routine job |
| Richer statistics | Weekly counts answer the first progress question |
| Templates gallery beyond a short starter set | Starters are enough for onboarding |
| Android and iOS parity checks as a release gate | Competitor reviews punish platform gaps; parity is required at MVP for the must-have list, and later features must ship on both |

### Optional or experimental

| Feature | Why it stays optional |
| --- | --- |
| Natural-language creation | Useful accelerator; needs a Turkish and English parse test |
| AI day rearrangement | Unproven for retention; competitors already claim AI |
| Streaks | Optional display only |
| Sports-league schedule import | Real parent job, different source of truth |
| Coaching journeys | Fabulous reviews show upsell and overwhelm risk |
| Social accountability | Not requested as a core job in the customer brief |
| Training load logs | Fitness persona needs a movable session first |

### Non-goals for MVP

Team projects, clinical advice, automatic calendar rewriting, and a hard paywall on reminders or recurrence.

## 10. UX validation

No primary research was run for this brief. The plan below is the next evidence step.

### 10.1 Prototype testing

Build a clickable prototype of onboarding, Today, quick create, missed-item recovery, and notification settings. Test on a phone-sized frame, in English and Turkish, light and dark mode.

### 10.2 Usability tests

Recruit 8 to 10 participants who currently have the problem: at least two who keep a calendar for work or study, two who track habits, two who manage household chores, and two who train weekly. Include Turkish-speaking and English-speaking participants. A convenience sample cannot support population claims.

Tasks:

1. Set up the app and place one real item on Today.
2. Create “drink water every day” in under four interactions.
3. Add a weekday 09:00 task with a second reminder.
4. Find the next item and complete it with one hand.
5. Snooze a reminder, then move a missed item to tomorrow.
6. Move tonight’s training session without losing the weekly target.
7. Turn on quiet hours and keep a meeting reminder allowed.
8. Switch the app to Turkish and confirm the date and time read correctly.

Success: task completed without help. Record time, wrong taps, and assists. Do not coach the happy path.

### 10.3 Interview questions

Ask after the tasks, about current behavior:

- Walk me through yesterday morning. Where did the plan live?
- When did you last miss something you meant to do? What did you do next?
- Which reminders do you still notice? Which do you swipe away?
- What made you stop using a planner or habit app?
- What would have to be true before you paid for this?
- If the app and your calendar disagree, which one do you trust?

### 10.4 UX metrics

No baseline exists yet. Review after the usability sessions and again 14 days after a later beta.

| Metric | Definition |
| --- | --- |
| Create success | Share of create tasks saved without assist |
| Time to first activity | Seconds from first open to first saved item |
| Today completion | Share of complete tasks done in one tap |
| Recovery success | Share of missed-item tasks resolved without help |
| Reminder comprehension | Share who can say what a notification will do |
| Turkish date accuracy | Share who read the date and time correctly |

### 10.5 Activation and retention events

- `onboarding_completed` or `onboarding_skipped`
- `activity_created`
- `activity_completed`
- `reminder_acted` with done, snooze, or open
- `item_rescheduled`
- `day_returned` on day 1, day 7, and day 14
- `notification_permission` granted or denied

Activation hypothesis: a person who creates one activity and completes one activity on day 0. Retention hypothesis: return on day 7 and complete at least one item. These are learning events. They are not success thresholds until a beta baseline exists.

Kill signal for the UX bet: in testing, most participants cannot create a repeating habit without help, or they cannot recover a missed item. If that happens, simplify creation and Today before adding features.

### 10.6 A/B tests

Run these only after the prototype test, and only one change at a time.

1. **Onboarding:** starter chips versus an empty Today with Add. Measure time to first activity and day-1 return.
2. **Permission timing:** ask on first launch versus after the first completion. Measure grant rate and day-7 reminder actions.
3. **Create sheet:** name plus Save only, versus name, time, and repeat visible. Measure completion time and error rate.
4. **Progress default:** weekly count versus streak. Measure day-14 return and whether people turn the other option on.

Do not A/B test a paywall on recurrence. The research already treats that gate as a complaint.

## Sources and evidence

Research briefs, read 2026-12-22:

- `research/01-market-analysis.md` — job, segments, hybrid work, Turkey pricing caution, and the open question of whether AI daily planning improves retention
- `research/02-competitor-analysis.md` — timeline gaps, paywalled recurrence, reminder reliability, calendar parity, handoff to watch a real morning
- `research/03-customer-research.md` — complaints, requested features, abandonment, payment reasons, provisional personas

Customer quotes in this brief are reused from those files, with the original URLs recorded there.

Guideline and locale pages opened 2026-12-22:

- WCAG 2.2 Understanding Contrast Minimum, https://www.w3.org/WAI/WCAG22/Understanding/contrast-minimum.html
- Apple Human Interface Guidelines, Accessibility, https://developer.apple.com/design/human-interface-guidelines/accessibility.md
- Apple Human Interface Guidelines, Buttons, https://developer.apple.com/design/human-interface-guidelines/buttons.md
- Material Design 3, Designing, https://m3.material.io/foundations/designing/structure
- Unicode CLDR Turkish date and time charts, https://www.unicode.org/cldr/charts/49/verify/dates/tr.html

## Claim log

| Claim | Tag | Basis |
| --- | --- | --- |
| Users repeatedly report forgetting, notification fatigue, setup friction, split tools, paywalls, and streak guilt | Fact, qualitative | Customer research |
| No reviewed competitor clearly joins habits, chores, work, and sport on one mobile timeline | Hypothesis in the competitor brief | Competitor matrix |
| Recurrence and reminders behind a paywall draw complaints | Fact, review evidence | Structured, Routinery, Todoist evidence in the research briefs |
| WCAG AA normal-text contrast minimum is 4.5:1 | Fact | WCAG understanding page |
| iOS default control size is 44×44 pt; Material touch target guidance is 48×48 dp | Fact | Apple HIG and Material pages |
| Turkish CLDR numeric dates use day.month.year and 24-hour times | Fact | CLDR Turkish charts |
| Hybrid Today list is the best default layout | Hypothesis | Layout comparison in this brief |
| Weekly counts should be the default progress display | Hypothesis | Streak-guilt quotes; needs a test |
| Permission after first completion will beat permission at launch | Hypothesis | Untested |
| Natural-language create helps repeat users | Hypothesis | Untested, including Turkish |
| Most users will pay for this all-in-one planner | Hypothesis | Customer research left this unestablished |

## Quality check

- Research question, method limits, current-journey failures, and absence of primary sessions are stated.
- Personas are tied to cited evidence and the requested audience.
- Recommendations are tagged as hypotheses.
- MVP scope lists non-goals.
- No other research file was modified.
- No application code was written.
- No visual mockup is claimed.
