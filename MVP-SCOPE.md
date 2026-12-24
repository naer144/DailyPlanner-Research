# MVP scope

Prepared: 2026-12-22  
Status: requirements for a possible first release. This file does not authorize implementation.

The MVP is the smallest release that can test the product promise: a calendar-using adult can run one personal day, keep repeating routines, get a reminder, and recover a miss, on iOS and Android, without paying for the basic loop.

## 1. Priority rules

| Priority | Meaning |
| --- | --- |
| P0 | Required to launch the commercial MVP. Without it, the promise cannot be tested. |
| P1 | Important shortly after launch, after reminder reliability and day-14 retention are readable. |
| P2 | Later enhancement. Useful, not required to learn whether the job is real. |
| P3 | Experimental or not recommended yet. |

## 2. Feature classification

| Feature | Priority | Why |
| --- | --- | --- |
| Today hybrid day list | P0 | The daily job |
| Quick create: name, when, repeat, save | P0 | Creation cost is a repeated abandonment reason |
| Item types: task, habit, chore, session, calendar event | P0 | The typed day is the differentiation |
| Recurrence, including weekdays, on the free tier | P0 | Paywalled repeat is a documented complaint |
| One standard reminder per timed item, free | P0 | A planner without a reminder fails the forget job |
| Complete, partial, skip, undo | P0 | Yes/no tracking and streak guilt are repeated complaints |
| Snooze, postpone, reschedule | P0 | Misses otherwise pile up or vanish |
| Missed-item recovery on Today | P0 | The recovery moment is part of the promise |
| Chore rollover | P0 | Customer research asked for unfinished household tasks to move forward |
| Quiet hours, reminder strength, daily cap | P0 | Notification fatigue is a repeated complaint |
| Calendar read for Google and Apple | P0 | People already keep time there. The app sits beside that calendar |
| Offline create and complete | P0 | The day must work without a network |
| Local notification actions: done, snooze, open | P0 | Completion cannot require opening a buried app |
| English and Turkish | P0 | Named launch languages |
| Onboarding that reaches a real Today item | P0 | First-session value |
| Account optional until sync is requested | P0 | First reminder should work before sign-in |
| Cross-device sync | P0 for the commercial MVP, behind account creation | Competitor research treats sync as parity. It can follow the first useful session |
| Week view | P0 | Deadlines and weekly session targets need a week |
| Basic weekly progress counts | P0 | Enough to answer “did I do this week?” |
| Settings: language, time format, quiet hours, calendar, notifications | P0 | Required to operate the reminder system |
| Export and account deletion | P0 if accounts exist | Store and privacy requirements |
| Notification permission education and failure banner | P0 | Silent reminder failure destroys trust |
| Android reboot reschedule | P0 | Android cancels alarms on shutdown |
| iOS rolling reminder window | P0 | Pending-notification limits must be confirmed on device and then designed for |
| Extra reminders per item, up to 3 | P1 | Useful, and a Pro candidate after the first reminder works |
| Alarm-grade mode | P1, after device spike | Platform-restricted. Must not be promised before the spike |
| Home-screen widgets | P1 | Requested in customer research. Secondary to a reliable Today screen |
| Time since last done | P1 | Requested for hygiene and chores. Can follow the basic habit |
| Weekly session target, such as 3 times this week | P1 | Fitness job. A movable session can launch in P0; the target can follow immediately |
| Natural-language create | P1 | Accelerator. Form remains the reliable path. Turkish parse needs its own test |
| Richer statistics | P2 | Weekly counts answer the first progress question |
| Two-way calendar write | P2 | Read-only import solves the first switching problem |
| Household sharing and family plan | P2 | Payment evidence exists. Multi-user setup is a barrier |
| Guided routine playback with timers | P2 | A checklist covers the first routine job |
| Watch completion | P2 | Secondary surface |
| Sports-league import | P2 | Real adjacent job, different source of truth |
| AI day draft | P3 | Unproven for retention. Competitors already claim AI |
| AI habit recommendations | P3 | Same |
| Coaching journeys | P3 | Fabulous reviews show upsell and overwhelm risk |
| Social accountability | P3 | Not a core job in the customer research |
| Training-load log | P3 | The fitness persona needs a movable session first |
| Medication, cycle, mood tracking | P3 | Privacy and health-data risk |
| Lifetime purchase | P3 | Support and sync costs remain after the sale |
| Team workspace | P3 | Different product |

## 3. First release definition

Platforms: iOS and Android phones.  
Languages: English and Turkish.  
Account: optional.  
AI: off, and absent.  
Paywall: absent from recurrence, Today, the first reminder, and calendar read.

### Main screens

1. Onboarding
2. Today
3. Week
4. Routines
5. You
6. Quick create sheet
7. Activity detail
8. Inbox, hidden when empty
9. Paywall, only when a Pro feature is requested

Navigation: Today, Week, Routines, You. Add is a button, not a tab.

```mermaid
flowchart TD
  Open[Open app] --> Today[Today]
  Today --> Week[Week]
  Today --> Routines[Routines]
  Today --> You[You]
  Today --> Add[Add]
  Add --> Create[Quick create]
  Create --> Today
  Today --> Detail[Activity detail]
  Week --> Detail
  Routines --> Detail
```

### Activity creation

Required fields: name.  
Default when: Today, Anytime.  
Optional on the first sheet: time, repeat.  
Hidden behind More: type, duration, category, extra reminder, notes.

Acceptance: a person can save “Buy soap” for today with name and Save. Target, untested: under 10 seconds.

### Categories

Work, Study, Health, Home, Training, Personal. Category is optional. Save never requires it.

### Recurrence

Free: off, daily, weekdays, weekly, and selected weekdays.  
A habit is an activity with repeat on.  
The next instance is generated from the rule. Completing today does not require opening Routines.

### Reminder system

- Timed item: one standard reminder at the item time, removable.
- Anytime habit: no reminder by default. Optional “only if not done by” time.
- Quiet hours: Quiet and Standard wait. Important still arrives.
- Daily cap: default 12, editable. Important items still send.
- Actions: Done, Snooze, Open.
- If permission is denied, Today shows one banner.

The MVP promises a scheduled reminder when permission is granted and the OS allows delivery. It does not promise that every reminder breaks through silent mode, Focus, or Do Not Disturb.

### Today screen

Hybrid day list: Anytime band, timed items in order, Now line, imported calendar events, missed items still visible, completed items collapsed.

### Weekly planning

Week shows the seven days, deadlines, and placed sessions. Month is a control inside Week, not a separate planning system. Drag is allowed and never the only way to move an item.

### Habit tracking

Completion happens on Today. Routines is the library. Default progress is a weekly count. Streaks are off unless the person turns them on. No notification announces a broken streak.

### Completion and postponement

| Type | Done | Miss |
| --- | --- | --- |
| Task | One tap | Stays missed until moved, skipped, or done late |
| Habit | Done, partial, or skip | That day stays missed. Tomorrow is a new instance |
| Chore | Done | Offers roll to the next day |
| Session | Done or partial | Can move inside the week |
| Calendar event | Remains calendar context. Local complete is optional | Stays as calendar history |

Postpone moves the activity. Snooze moves the reminder.

### Basic statistics

Today: count of done items.  
Routines: weekly count per habit or session.  
No charts required for launch.

### Account and settings

Settings: language, 12/24-hour time, week start, quiet hours, default reminder strength, calendar connections, notification permission status, export.  
Account: Sign in with Apple and Google, only when the person wants sync or a second device.  
Deletion and export are available once an account exists.

### Onboarding

1. Confirm language.
2. One sentence: see today and get reminded.
3. Optional starter chips.
4. Today with any accepted starters.
5. After the first completion, ask for notification permission with a reason tied to that item.
6. Offer calendar read.
7. Offer account only for sync.

Every step except language can be skipped.

## 4. P0 feature notes

| Feature | User problem | Complexity | Dependencies | Acceptance criteria |
| --- | --- | --- | --- | --- |
| Today | The person cannot see the next action without opening several apps | Medium | Local database, item types | Opening the app shows Today. Timed items are in time order. Anytime items are in their own band. |
| Quick create | Setup costs more than the action | Low | Today | Name and Save create a Today item. Repeat is available without payment. |
| Typed items | A habit, chore, meeting, and gym session need different rules | Medium | Domain model | Each type follows the completion table in section 3. |
| Recurrence | Routines disappear unless rebuilt every day | Medium | Local scheduler | A weekday habit appears on the next weekday without re-entry. Free users can create it. |
| Reminders | People forget the habit, the meeting, or the app | High | OS permission, local scheduler | With permission granted, a scheduled reminder is requested for the chosen local time. Denial shows a banner. |
| Complete and undo | Logging must be lighter than the habit | Low | Today | One tap marks done. Undo remains available on the row. |
| Miss recovery | Missed items vanish or become guilt | Medium | Today, recurrence | A missed timed item stays visible with Move, Skip, and Done. |
| Calendar read | Rebuilding meetings creates two days | High | Calendar permission | After the person connects a calendar, events appear on Today as calendar events. Editing them in this app is out of scope. |
| Offline use | A planner that needs a network fails on the move | Medium | Local database | Create and complete work in airplane mode. |
| Quiet hours and cap | Noisy apps get silenced | Medium | Reminder settings | Quiet hours hold non-important reminders. The daily cap is visible and editable. |
| Sync | People pay for a second device and backup | High | Account, backend | A signed-in user can restore the plan on a second device. Conflict rule: last write wins, completions kept as events. |
| English and Turkish | Launch languages | Medium | Copy review | All P0 screens have both languages. Dates follow locale. Turkish copy is reviewed by a fluent speaker before release. |

## 5. Screen specifications

These are low-fidelity content specifications, not visual designs.

### Today

```text
Today                                    Tue 22 Dec
4 of 7 done

NOW  14:10
Anytime
[ ] Drink water
[ ] Brush teeth
[x] Medicine

14:00  Team meeting          calendar
15:30  Study block           45 min
18:00  Gym                   Move

Missed
09:00  Send form             Move  Skip  Done

[ Add ]
Today    Week    Routines    You
```

Empty state: “Nothing planned yet.” One Add button. Starter chips optional.

### Quick create

```text
New
[ Name................................ ]
When     Today / Time / Anytime
Repeat   Off / Daily / Weekdays / Weekly
More options
[ Save ]
```

Keyboard opens on the name field. Save stays visible.

### Week

Seven day columns or a day strip plus the selected day’s list. Each day shows a count of open items. Selecting a day shows that day’s list with the same completion controls as Today.

### Routines

List of repeating items and weekly counts. New habit uses the same create sheet. Progress is “3 of 5 days,” not a red broken streak.

### You

Language, time, quiet hours, reminder defaults, calendars, account, export, delete account, reminder-permission status.

### Activity detail

Name, type, when, repeat, reminders, notes, history, edit, delete. Destructive delete asks for confirmation.

## 6. Critical journeys

### First session

```mermaid
flowchart TD
  Launch[First launch] --> Lang[Confirm language]
  Lang --> Today[Today]
  Today --> Add[Add one real item]
  Add --> Done[Complete it]
  Done --> Perm[Ask notification permission]
  Perm --> Cal[Optional calendar]
  Cal --> Sync[Optional account]
```

### Recover a miss

```mermaid
flowchart TD
  Due[Timed item reaches its time] --> Open{Still open?}
  Open -->|No| Done[Completed]
  Open -->|Yes| Missed[Visible as missed]
  Missed --> Move[Move]
  Missed --> Skip[Skip]
  Missed --> Late[Done late]
```

### Reminder action

Notification offers Done, Snooze, and Open. Snooze schedules a new local reminder. Completing from the notification updates local data even if the app UI is closed.

## 7. Experience rules

**First screen.** Today. Not a dashboard, not a habit grid, not a paywall.

**Add in under 10 seconds.** Name, Save. Time and repeat are optional on the same sheet. This time target is a design hypothesis until a usability test measures it.

**Timeline, list, or calendar.** Default is a hybrid day list: time order plus an Anytime band. A dense timeline can wait. A month calendar is not the home screen.

**Recurring activities.** Created from the same sheet. Free. Habits appear on Today. Routines is the library.

**Missed activities.** Stay visible. Tasks wait. Habits miss that day only. Chores can roll. Sessions can move inside the week.

**Notification frequency.** One reminder by default. Quiet hours. Daily cap. Batch optional later. No marketing notifications.

**Avoid overwhelm.** Four tabs. Progressive create. Completed items collapse. No streak warnings. No feature carousel.

**Habits and one-time tasks.** Same Today list. Type changes the completion rule. Habits are not a separate app inside the app.

**Overlaps.** Both items stay visible with an “Overlaps” label. The app does not auto-move a meeting.

## 8. Excluded from MVP

These stay out even if they appear in the original product overview:

- Shopping lists as a separate module
- Bill pay or bank connections
- Maintenance inventory
- AI-generated daily plans
- Smart AI rescheduling
- Natural-language create as a required path
- Weekly AI summaries
- Habit recommendations
- Widgets, watch, and household sharing
- Two-way calendar write
- Alarm-grade mode before the device spike
- Family plan
- Ads
- Lifetime purchase

## 9. MVP success criteria

The MVP is successful as a learning release only if a beta cohort can:

- create a repeating item without help;
- complete an item from Today in one tap;
- receive a scheduled reminder on a test device with permission granted;
- recover a missed item;
- return on day 7 and complete at least one item.

Commercial success thresholds are in `GO-NO-GO-ANALYSIS.md`. A working build that people stop opening is a failed MVP.
