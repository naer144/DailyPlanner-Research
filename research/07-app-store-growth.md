# App Store and Google Play growth research

Status: complete for Phase 5 store-growth research. No application development was started. No listing was published. No paid campaign was run.

Prepared: 2026-12-24  
Access date for every source opened for this brief: 2026-12-24  
Stores: Apple App Store and Google Play  
Storefronts opened: United States and Turkey  
Languages: English and Turkish  
Audience: an adult who already uses a phone calendar and still keeps habits, chores, or training in another tool  
Primary metric now: store-listing comprehension and page-to-install conversion after a real listing exists. Before a build exists, the metric is waitlist conversion on the landing page, which this brief does not measure.

This brief uses `app-store-growth`. Audience and promise come from `PRODUCT-DECISION.md` and `MVP-SCOPE.md`. Competitive listing context comes from `research/02-competitor-analysis.md` and from store pages reopened today. Market size is not redone here. Unit economics are not redone here.

Claim tags:

- **Fact:** observed on an official, store, or help page opened on 2026-12-24.
- **Estimate:** a calculated or third-party figure, with the source named.
- **Hypothesis:** a growth belief to test. It is not a measured result for this product.
- **Unknown:** not available from public pages, or requiring App Store Connect or Play Console data that does not exist yet.

## 1. Growth question

How should a later English and Turkish listing help the first customer find, understand, and install a typed personal day, without promising an all-in-one life OS, an AI planner, or Clock-app alarms?

The product does not exist in either store. There is no App Store Connect data, no Play Console data, and no paid app-intelligence seat. Ranking, keyword volume, and conversion for this product are unknown.

The decision this brief supports is narrower: what the listing must say, what it must not say, which store rules constrain the copy, and which tests can be run only after a listing exists.

## 2. What the listing is allowed to promise

From `PRODUCT-DECISION.md` and `MVP-SCOPE.md`, the public promise that can be tested is:

**One Today view where a habit, a chore, a task, a training session, and a calendar event can sit together, each with its own completion rule and reminder.**

The listing may say:

- habits, chores, tasks, sessions, and calendar events on one day
- free recurrence and one standard reminder
- miss recovery: skip, move, or roll a chore forward
- read-only calendar events beside personal items
- English and Turkish

The listing must not say:

- all-in-one life management, shopping, bills, or family sharing
- AI daily planning
- alarm-grade reminders that break through silent mode or Focus, until a device spike and platform permission path exist
- two-way calendar write
- health, medication, cycle, or diagnosis tracking
- prices, “#1”, “best”, or competitor names in title, subtitle, or screenshots

**[Hypothesis]** A listing that shows the typed day will convert the first customer better than a listing that says “planner” or “habit tracker” alone. This is untested.

## 3. Store rules that constrain the listing

### 3.1 Apple App Store

**[Fact]** App name: up to 30 characters. It should be simple, memorable, and hint at what the app does. Avoid generic terms or names too similar to existing apps. Source: https://developer.apple.com/app-store/product-page/

**[Fact]** Subtitle: up to 30 characters. It summarizes the app and appears under the name. Avoid generic claims such as “world’s best app.” The same page says the subtitle can be updated with a new version.

**[Fact]** Keywords: 100 characters total, comma-separated, no spaces after commas. Do not repeat words already in the name, subtitle, or category. Do not use competing app names, trademarked terms, or irrelevant terms. Improper keywords are a common rejection reason. Promotional text does not affect search ranking. Sources: https://developer.apple.com/app-store/product-page/ and https://developer.apple.com/app-store/search/

**[Fact]** Search results are based on text relevance, including title, subtitle, keywords, and primary category, and on user behavior, including downloads, ratings, and reviews. Source: https://developer.apple.com/app-store/search/

**[Fact]** Screenshots: at least one, up to 10. The first one to three can appear in search results when no preview is available. Screenshots should show the app in use. Guideline 2.3.3: screenshots should show the app in use, and not merely title art, a login page, or a splash screen. Sources: https://developer.apple.com/app-store/product-page/ and https://developer.apple.com/app-store/review/guidelines/

**[Fact]** iPhone submission requires at least one screenshot for iPhone with Dynamic Island, medium display. If the app supports iPad, a 13-inch iPad screenshot is also required. Images cannot include alpha or transparency. Source: https://developer.apple.com/help/app-store-connect/reference/app-information/screenshot-specifications/

**[Fact]** App previews can be up to 30 seconds, up to three per page, and must use footage captured on the device. Source: https://developer.apple.com/app-store/product-page/ and Guideline 2.3.4.

**[Fact]** Description: the first sentence matters because it is readable without expanding. Do not add unnecessary keywords to improve search. Avoid specific prices in the description. Source: https://developer.apple.com/app-store/product-page/

**[Fact]** Promotional text: up to 170 characters, editable without a new version. Source: https://developer.apple.com/app-store/product-page/

**[Fact]** Guideline 2.3.7: choose a unique name, assign accurate keywords, and do not pack metadata with trademarked terms, popular app names, pricing, or irrelevant phrases. Subtitles must not reference other apps or make unverifiable claims. Guideline 2.3.2: if the app has in-app purchases, the description, screenshots, and previews must make clear which featured items require purchase. Source: https://developer.apple.com/app-store/review/guidelines/

**[Fact]** Primary category determines where the app appears when people browse or filter search. Productivity is defined as apps that make a specific process or task more organized or efficient, with examples including task management and calendar management. Health & Fitness includes fitness and workout tracking. Choosing an irrelevant category can cause rejection. Sources: https://developer.apple.com/app-store/categories/ and Guideline 2.3.5.

**[Fact]** Privacy nutrition labels are required for new apps and updates. The label must cover the app and third-party partners. “Collect” means transmitting data off the device beyond what is needed to service the request in real time. Source: https://developer.apple.com/app-store/app-privacy-details/

**[Fact]** Ratings can be requested with the system prompt. The ratings page still names SKStoreReviewController and a maximum of three prompts in 365 days. Ask after a completed action, and do not interrupt the person. Custom review prompts are disallowed. Guideline 5.6.1 requires the provided API. Sources: https://developer.apple.com/app-store/ratings-and-reviews/ and https://developer.apple.com/app-store/review/guidelines/

**[Fact]** Pre-order publishes a limited product page before release. Brand-new apps can set a release day 2 to 180 days after the pre-order is published. People who pre-order are not notified by Apple if the date changes. Source: https://developer.apple.com/app-store/pre-orders/

**[Fact]** Custom product pages: up to 70 additional pages, with their own screenshots, promotional text, previews, and keywords. They can appear in search for assigned keywords. Apple’s page states that developers see a 2.5 percentage point average conversion increase when referring people to a custom product page, compared with a 1.6% average conversion rate on default product pages. That is Apple’s published average, not a forecast for this app. Source: https://developer.apple.com/app-store/custom-product-pages/

**[Fact]** Product page optimization can test up to three treatments of icon, screenshots, and previews against the default page, for up to 90 days. The app must already be Ready for Distribution. Source: https://developer.apple.com/app-store/product-page-optimization/

### 3.2 Google Play

**[Fact]** Title: 30 characters or less. It must describe the app. Do not use “Free”, “No Ads”, ranking claims, emojis, or a false relationship to another company. Source: https://support.google.com/googleplay/android-developer/answer/13393723?hl=en

**[Fact]** Short description: 80 characters or less. No pricing, ranking, or call-to-action such as “download now”. Do not add unnecessary keywords to improve search. Source: https://support.google.com/googleplay/android-developer/answer/9866151?hl=en

**[Fact]** Full description: up to 4,000 characters. Do not repeat the short description. Do not use keyword blocks. Do not include unattributed testimonials. Do not compare the app with other apps. Metadata rules apply to every translation. Sources: https://support.google.com/googleplay/android-developer/answer/13393723?hl=en and https://support.google.com/googleplay/android-developer/answer/9898842?hl=en

**[Fact]** At least two screenshots across device types are required to publish. For recommendation formats that use screenshots, apps need at least four screenshots at 1080 px or higher, 9:16 portrait at minimum 1080×1920 or 16:9 landscape at minimum 1920×1080. Screenshots must show the actual in-app experience. Source: https://support.google.com/googleplay/android-developer/answer/9866151?hl=en

**[Fact]** Play search ranking uses ratings, reviews, downloads, and other factors. The weights are proprietary. Localizing the listing can help worldwide discovery. Source: https://support.google.com/googleplay/android-developer/answer/4448378?hl=en

**[Fact]** Incentivized ratings, reviews, or installs are prohibited. Forced rating pop-ups are prohibited. Source: https://support.google.com/googleplay/android-developer/answer/9898684?hl=en

**[Fact]** The Play In-App Review API should be triggered after the person has used the app enough to give useful feedback. Do not ask “Do you like this app?” before the card. Do not attach the API to a “rate us” button, because a quota may hide the dialog. Calling the flow more than once in a short period, for example less than a month, might not show a dialog. Source: https://developer.android.com/guide/playcore/in-app-review. Page last updated 2026-01-30 UTC.

**[Fact]** Pre-registration can run for up to 90 days per country. A complete translated listing is recommended before the campaign starts. Personal developer accounts created after 13 November 2023 must meet Play’s testing requirements before pre-registration. Source: https://support.google.com/googleplay/android-developer/answer/9859047?hl=en

**[Fact]** Custom store listings: up to 50. They can target country, search keywords, pre-registration, ads traffic, or a unique URL. Custom listings are not automatically translated. Source: https://support.google.com/googleplay/android-developer/answer/9867158?hl=en

**[Fact]** Store listing experiments can test icon, feature graphic, screenshots, and, in localized experiments, descriptions. One default graphics experiment or up to five localized experiments can run at a time. Source: https://support.google.com/googleplay/android-developer/answer/12053285?hl=en

## 4. Competitive listing snapshot, 2026-12-24

Ratings and chart positions are dated snapshots. They are not this product’s expected rank. Chart position is territory-specific and can change daily.

### 4.1 Apple App Store names, subtitles, and ratings

| Product | US name | US subtitle | US rating | TR rating | TR chart, Productivity | Category |
| --- | --- | --- | --- | --- | --- | --- |
| TickTick | TickTick:To-Do List & Calendar | Task remind, planner,countdown | 4.9, 48K | 4.8, 2k | No. 177 | Productivity |
| Todoist | Todoist: To Do List & Calendar | Task manager & Reminders | 4.8, 132K | 4.7, 3.5k | No. 180 | Productivity |
| Structured | Structured: Daily Planner Todo | US: Visual Calendar for Routines. TR: Visual Calendar & Organiser | 4.8, 170K | 4.8, 5.1k | No. 177 | Productivity |
| Routinery | Routine Planner, Habit Tracker | Daily Time Management for ADHD | 4.7, 18K | 4.6, 90 | No chart position on the opened TR header | Productivity |
| Fabulous | Fabulous: Daily Habit Tracker | US: Morning Routines & ADHD Help. TR: Healthy Routines & Motivation | 4.4, 90K | 4.4, 1.2k | No chart position on the opened TR header | Health & Fitness |
| Google Calendar | Google Calendar: Get Organized. TR name: Google Calendar: Get Organised | US: Easily plan & schedule. TR: Easily plan and schedule | 4.5, 133K | 4.4, 1.5k | No. 33 | Productivity |

Sources, opened 2026-12-24:

- https://apps.apple.com/us/app/ticktick-to-do-list-calendar/id626144601
- https://apps.apple.com/tr/app/ticktick-to-do-list-calendar/id626144601
- https://apps.apple.com/us/app/todoist-to-do-list-calendar/id572688855
- https://apps.apple.com/tr/app/todoist-to-do-list-calendar/id572688855
- https://apps.apple.com/us/app/structured-daily-planner-todo/id1499198946
- https://apps.apple.com/tr/app/structured-daily-planner-todo/id1499198946
- https://apps.apple.com/us/app/routinery-routine-planner/id1450486923
- https://apps.apple.com/tr/app/routinery-routine-planner/id1450486923
- https://apps.apple.com/us/app/fabulous-daily-habit-tracker/id1203637303
- https://apps.apple.com/tr/app/fabulous-daily-habit-tracker/id1203637303
- https://apps.apple.com/us/app/google-calendar-get-organized/id909319292
- https://apps.apple.com/tr/app/google-calendar-get-organized/id909319292
- iTunes lookup, US and TR: `https://itunes.apple.com/lookup?id=626144601,572688855,1499198946,1203637303,1450486923,497328576,909319292&country=us` and the same ids with `country=tr`

**[Fact]** On the Turkey App Store pages opened today, TickTick, Todoist, Structured, Routinery, Fabulous, and Google Calendar still show English names and English subtitles. Structured’s Turkey subtitle uses British spelling, “Organiser”. Fabulous’s Turkey subtitle, “Healthy Routines & Motivation”, differs from its US subtitle.

**[Fact]** TickTick’s Turkey App Store language list includes Turkish. Todoist’s US language list includes Turkish. Structured’s Turkey language list includes Turkish. Routinery’s Turkey language list does not include Turkish. Fabulous’s Turkey language list is English, French, German, Japanese, Portuguese, Simplified Chinese, and Spanish. It does not include Turkish.

**[Fact]** Google Calendar’s Turkey App Store Productivity chart position, No. 33, is higher than TickTick’s No. 177, Structured’s No. 177, and Todoist’s No. 180 on the same day. Chart rank is not search volume.

**[Fact]** iTunes lookup average ratings differ slightly from the rounded listing ratings. Example: TickTick US lookup average 4.85573 from 47,701 ratings, while the listing shows 4.9 from 48K. Use the listing figure when describing what a shopper sees, and the lookup figure when a precise count is needed.

### 4.2 Google Play titles and short descriptions

| Product | US title | US short description | US rating and scale | TR title | TR short description |
| --- | --- | --- | --- | --- | --- |
| TickTick | TickTick:To Do List & Calendar | Your second brain for organizing your life: to-do, calendar, reminder. | 4.6, 168K reviews, 10M+ | Same English title | Hayatınızı organize eden ikinci beyniniz: yapılacaklar, takvim, hatırlatma. |
| Todoist | Todoist: To Do List & Calendar | Organize tasks, capture ideas by voice, and keep your teamwork on the same page. | 4.6, 310K reviews, 50M+ | Todoist: To do list ve Takvim | Görevlerini düzenle, fikirleri sesle kaydet, ekip çalışmasını aynı noktada tut. |
| Structured | Structured - Daily Planner | Daily planner & to-do list to organize your day and build structure | 4.5, 33.7K reviews, 1M+ | Same English title | Günlük planlayıcı ve yapılacaklar listesi ile gününüzü düzenleyin ve yapı oluşturun. |
| HabitNow | HabitNow Daily Routine Planner | To-do list, Habit Tracker, Routine Planner and Reminders. All in just one app! | 4.8, 94.2K reviews, 5M+ | Same English title | Yapılacaklar listesi, Habit Tracker, Rutin Planlayıcı ve Hatırlatıcılar. Hepsi tek bir uygulamada! |
| Routinery | Routine Planner, Habit Tracker | Daily Habit Tracker & Structured Routine Planner — Focus Reminder & To Do List | 4.4, 18.9K reviews, 1M+ | Same English title | Günlük Alışkanlık Takipçisi ve Yapılandırılmış Rutin Planlayıcısı — Odaklanma Hatırlatıcısı ve Yapılacaklar Listesi |
| Google Calendar | Not reopened in English today | — | Earlier competitor file, 2026-12-22: 4.6 header, 10B+ | Google Takvim | Google Workspace’teki Google Takvim ile gününüzü en iyi şekilde değerlendirin |

Sources, opened 2026-12-24:

- https://play.google.com/store/apps/details?id=com.ticktick.task&hl=en_US&gl=US
- https://play.google.com/store/apps/details?id=com.ticktick.task&hl=tr&gl=TR
- https://play.google.com/store/apps/details?id=com.todoist&hl=en_US&gl=US
- https://play.google.com/store/apps/details?id=com.todoist&hl=tr&gl=TR
- https://play.google.com/store/apps/details?id=io.unorderly.structured&hl=en_US&gl=US
- https://play.google.com/store/apps/details?id=io.unorderly.structured&hl=tr&gl=TR
- https://play.google.com/store/apps/details?id=com.habitnow&hl=en_US&gl=US
- https://play.google.com/store/apps/details?id=com.habitnow&hl=tr&gl=TR
- https://play.google.com/store/apps/details?id=com.alt.goodmorning&hl=en_US&gl=US
- https://play.google.com/store/apps/details?id=com.alt.goodmorning&hl=tr&gl=TR
- https://play.google.com/store/apps/details?id=com.google.android.calendar&hl=tr&gl=TR

**[Fact]** Play header rating and ratings-section count can differ on the same page. TickTick US shows 4.6 and 168K reviews in the header, and 4.6 with 161K reviews in the ratings section. Record both when they differ.

**[Fact]** HabitNow’s Turkey Play page shows 4.6 stars. The US page shows 4.8. Storefront ratings are not interchangeable.

**[Fact]** Routinery’s Turkey Play page shows 4.1 stars. The US page shows 4.4.

**[Fact]** Several Turkey Play listings translate the description and short description while leaving the title in English. Todoist is an exception in this set: the Turkey title is “Todoist: To do list ve Takvim”. Google Calendar’s Turkey title is “Google Takvim”.

### 4.3 Listing language already used by competitors

**[Fact]** Observed category words on opened pages include: to-do list, calendar, daily planner, habit tracker, routine planner, reminders, task manager, visual calendar, and ADHD.

**[Fact]** Observed Turkish words on opened Turkey pages include: yapılacaklar, takvim, hatırlatma, hatırlatıcı, günlük planlayıcı, alışkanlık, rutin, and görev.

**[Fact]** “All in one” and “second brain” already appear in competitor copy. TickTick’s US Play short description is “Your second brain…”. HabitNow’s US short description says “All in just one app!” Structured’s US App Store description says it puts everything in one place and also mentions habit tracking, while Structured’s help page, cited in the earlier competitor brief, says the product has no habit tracking. Listing claims and help-page claims can diverge. This brief does not re-open that help page today.

**[Hypothesis]** A new listing that repeats “all-in-one”, “second brain”, or “AI planner” will look like the existing set. The typed day is the line that is not already the default subtitle in this snapshot.

## 5. Search and browse demand

No App Store Connect search-term report and no Play Console search-term report exist for this product. No paid keyword tool was used. Search volume, difficulty, and rank are **unknown**.

What can be used now is query language, not volume.

### 5.1 Category queries to treat as hypotheses

English category language observed on competitor listings, and therefore plausible search language:

- daily planner
- to do list
- habit tracker
- routine planner
- reminder
- calendar

Turkish category language observed on competitor listings:

- günlük planlayıcı
- yapılacaklar
- alışkanlık
- rutin
- hatırlatıcı
- takvim
- görev

**[Hypothesis]** The first customer may also search for the job in mixed language, such as “to do list”, even on a Turkish phone. Todoist’s Turkey Play title keeps “To do list” beside “Takvim”, which is consistent with that mixed usage. It does not prove search volume.

**[Hypothesis]** Branded queries such as “TickTick”, “Structured”, or “Google Calendar” are competitor demand. A new app should not put those names in keywords. Apple and Play both prohibit irrelevant or misleading references to other apps.

**[Fact]** Apple says popular functional terms can drive traffic and are highly competitive, especially for a newer or smaller app. Less common terms drive less traffic and are less competitive. Source: https://developer.apple.com/app-store/search/

**[Fact]** Play Console can later show the search terms that brought people to a listing. That report does not exist until the app is published. Source: https://support.google.com/googleplay/android-developer/answer/9859173?hl=en

### 5.2 Browse and category

**[Fact]** TickTick, Todoist, Structured, Routinery, Any.do, and Google Calendar are in Productivity on the App Store lookup opened today. Fabulous is in Health & Fitness.

**[Hypothesis]** Primary category Productivity is the accurate choice for a day planner with tasks, reminders, and calendar read. Lifestyle is a possible secondary category. Health & Fitness would mis-describe the MVP, which excludes health tracking.

**[Unknown]** Whether Productivity browse traffic in Turkey or the United States can produce retained users for a new listing. Chart neighbors today include free defaults and established paid apps.

### 5.3 Seasonality

**[Hypothesis]** January and back-to-school periods may raise planning searches. Apple names seasonal terms as competitive. No seasonal series was opened for this brief. Do not plan launch around an unmeasured January spike.

## 6. Planned listing audit

The brand name is not locked. The drafts below are treatments to test, not approved store copy. A fluent Turkish speaker must review the Turkish lines before any submission.

### 6.1 Apple, English

| Field | Draft | Limit check | Why |
| --- | --- | --- | --- |
| Name | `[Brand]: Daily Planner` | Keep at or under 30 characters | Hints at the job. The brand must be distinctive |
| Subtitle | `Habits, tasks & calendar` | 24 characters | Names the join without saying all-in-one |
| Keywords | `habit,routine,reminder,chore,schedule,today,recur` | Count before submit; do not repeat name or subtitle words | Specific job words. No competitor names |
| First description sentence | `See today’s habits, chores, tasks, and calendar events in one list, and recover a miss without faking a streak.` | First sentence is the unread-more line | States the typed day and miss recovery |

### 6.2 Apple, Turkish

| Field | Draft | Limit check | Why |
| --- | --- | --- | --- |
| Name | `[Brand]: Günlük Plan` | Keep at or under 30 characters | Uses the Turkish job word seen on competitor pages |
| Subtitle | `Alışkanlık, görev, takvim` | 25 characters | Same join, in Turkish |
| Keywords | `rutin,hatırlatıcı,yapılacak,tekrar,bugün` | Do not repeat subtitle words | Turkish search language observed on listings |
| First description sentence | `Bugünün alışkanlıklarını, işlerini, görevlerini ve takvim etkinliklerini tek listede görün; kaçırdığınız maddeyi kurtarın.` | Review by a fluent speaker | Same promise, not a machine-translated slogan |

### 6.3 Google Play, English

| Field | Draft | Limit check |
| --- | --- | --- |
| Title | `[Brand]: Daily Planner` | 30 characters or less |
| Short description | `Habits, chores, tasks, and calendar events on one day.` | Count; stay at or under 80 |
| Full description opening | Same first sentence as the App Store draft, then the free loop: recurrence, one reminder, miss recovery, calendar read | No price, no ranking, no competitor comparison |

### 6.4 Google Play, Turkish

| Field | Draft | Limit check |
| --- | --- | --- |
| Title | `[Brand]: Günlük Plan` | 30 characters or less |
| Short description | `Alışkanlık, iş, görev ve takvim tek günde.` | Stay at or under 80; fluent review |
| Full description opening | Turkish version of the typed-day sentence | Human translation, not an unreviewed machine translation |

**[Fact]** Play says professional translation can lead to better search results than relying only on automated translation. Source: https://support.google.com/googleplay/android-developer/answer/4448378?hl=en

**[Fact]** Apple says to localize description, keywords, previews, and screenshots for each market, and that the name and keywords can be tailored by market. Source: https://developer.apple.com/app-store/product-page/

### 6.5 Screenshots and preview

Required story, in order:

1. Today, showing a habit, a task, and a calendar event together.
2. Quick create of a repeating weekday item.
3. A reminder on that item, described as a reminder.
4. A missed item with skip, move, or roll-forward.
5. Week view.
6. Turkish screenshots with Turkish UI, not English UI with a translated caption only.

**[Hypothesis]** The first screenshot should be the finished Today list, because Apple says the first images appear in search and should show the essence of the app.

Do not show:

- AI chat
- shopping or bills
- family sharing
- an alarm that claims to override silent mode
- a paywall on recurrence or the first reminder
- real personal calendar titles

**[Fact]** Guideline 2.3.9 requires fictional account information in screenshots, not data from a real person.

A 15–30 second preview, if made later, should show create, Today, complete, and recover. No preview exists yet.

### 6.6 Privacy labels

Until the build exists, the exact label is unknown. The planned data boundary from the roadmap is:

- calendar read is user content
- account email exists only if the person creates an account
- analytics must not include activity titles
- no advertising SDK in the MVP plan

**[Fact]** Apple requires the privacy label to match actual collection, including third-party partners. Play Data safety on competitor pages is developer-declared. TickTick’s US Play page says no data shared with third parties and lists location and personal info among collected types. Structured’s US Play page says device or other IDs may be shared. Those declarations are competitor facts, not a template to copy.

### 6.7 Age rating and category

**[Hypothesis]** A personal planner without unrestricted web, social, or health diagnosis content is likely to land at a low age rating. The actual rating depends on the questionnaires. Do not state 4+ in marketing until the questionnaires are completed.

Primary category: Productivity.  
Secondary category: Lifestyle, only if it remains accurate.

## 7. Conversion diagnosis

There is no listing to diagnose. The conversion risk can still be named.

| Risk | Why it matters | Listing response |
| --- | --- | --- |
| The shopper cannot tell this from TickTick or Structured | Both already use planner, calendar, and habit language | First screenshot and subtitle show the typed day, not a feature collage |
| The shopper expects a calendar replacement | Google Calendar is the free default and ranks high in the Turkey Productivity chart snapshot | Copy says calendar events appear on Today. It does not say the app replaces the calendar |
| The shopper expects an alarm clock | Structured reviews opened today still ask for alarms rather than notifications | Say reminder. Do not say alarm until the spike passes |
| Turkish shoppers bounce on English UI | HabitNow and Routinery Turkey reviews opened today ask for Turkish | Turkish listing and Turkish screenshots are P0 for the Turkey storefront |
| Free loop looks paid | Structured reviews still complain that repeat is paid | If recurrence is free, the listing and screenshots must show a repeating item without a lock |
| Privacy surprise | Calendar titles are sensitive | Label calendar access before the permission prompt, and match the store label |

### Creative tests, after a listing exists

Each test changes one main variable. None of these tests can run before a published listing.

| Test | Variable | Success metric | Stop rule |
| --- | --- | --- | --- |
| A | First screenshot: finished Today list versus feature collage | App Store conversion rate, or Play listing CTR | Keep the default if the test cannot reach the console’s confidence rule |
| B | Subtitle: “Habits, tasks & calendar” versus “Plan today, recover misses” | Same | Do not change name and subtitle in the same test |
| C | Turkish screenshot set versus English screenshots on the Turkey storefront | Turkey conversion or CTR | If Turkish assets lose, inspect translation quality before discarding Turkish |
| D | Custom page for “habit tracker” intent versus default page | Custom-page conversion in App Analytics | Use only after the default page converts |

**[Fact]** Apple product page optimization needs the app to be Ready for Distribution. Play experiments need a published listing. Pre-order and pre-registration can publish a listing earlier, under the rules in section 3.

Apple’s published custom-page average is not a target for these tests.

## 8. Ratings, reviews, and reputation

**[Fact]** Competitor ratings in this set are high on the US App Store for TickTick, Todoist, and Structured, at 4.8 or 4.9. A new app will launch with no rating. Apple says a summary rating with few ratings may discourage downloads, and that resetting the summary rating should be used sparingly.

Review themes visible on pages opened today, from listing-selected reviews, not a coded sample:

- Structured US Play, December 2026: repeat locked behind a paywall; notifications rather than alarms; widgets unreliable.
- HabitNow Turkey Play: requests for Turkish language support, including a 4 December 2026 review.
- Fabulous Turkey App Store: a 10 January 2020 review asks for a Turkish version. The language list opened today still omits Turkish.
- Routinery Turkey Play: requests for Turkish language and a Turkey-appropriate price.
- Todoist Turkey Play, 30 November 2026: a reviewer says set reminders did not notify.
- TickTick Turkey Play, 2 December 2026: a billing and membership complaint.

These quotes are **[Fact]** as visible review text. They are not prevalence estimates.

Ethical rating plan, after launch:

1. Ask only after the person has completed a real day action, such as finishing Today or recovering a miss.
2. Use Apple’s system prompt and Play’s In-App Review API.
3. Do not ask on first launch, after a crash, or during reminder setup.
4. Do not offer Pro time, a discount, or any reward for a rating.
5. Put a support contact in settings and on the store page.
6. Reply to low ratings that describe reminder failure or billing, without asking for a higher star rating.
7. Do not reset the App Store summary rating at launch.

**[Hypothesis]** The first reviews will mention reminder reliability and whether the free loop is actually free. Those reviews are product evidence, not only store evidence.

## 9. Acquisition and retention map

Store growth that ignores day-7 return will buy the wrong users.

| Channel | What it can prove | Constraint |
| --- | --- | --- |
| Store search | Whether category language finds the listing | No rank or volume is known yet |
| Store browse | Whether Productivity placement produces visits | New apps start without chart history |
| Landing page and waitlist | Whether the narrower promise earns an email | Does not prove install or retention |
| Pre-order or pre-registration | Whether a store page can collect intent before launch | Needs a reviewed listing. Play pre-registration lasts up to 90 days per country |
| Apple Ads or Google Ads | Whether a click can be bought | Financial model already treats paid acquisition as unsupported until retention and conversion beat the base case. Do not start paid scale from this brief |
| Short video of one morning | Whether the typed day is understandable in a few seconds | Creative test, not a retention test |
| Communities | Language and objections | No spam, no fake reviews |

Retention moments that also protect the store rating:

- first reminder arrives
- missed item can be recovered
- free recurrence works
- Turkish copy is trustworthy
- permission denial is explained, with a path to settings

**[Hypothesis]** If reminders fail, store conversion work will not save the listing. Rating and review text will record the failure.

## 10. Measurement plan

### Before a store listing exists

- Landing-page conversion, English and Turkish, using the thresholds in `GO-NO-GO-ANALYSIS.md`
- Interview language: the words people use for the missed item
- No store metric

### After App Store Connect exists

**[Fact]** App Analytics conversion rate is total downloads and pre-orders divided by unique device impressions. Impressions count views on Today, Games, Apps, and Search for more than one second, and include product page views. Metrics appear after at least five first-time downloads or pre-orders. Source: https://developer.apple.com/help/app-store-connect-analytics/reference/metrics-definitions/

Read, by storefront and source type:

- impressions
- product page views
- conversion rate
- search versus browse versus referral
- later: retention and proceeds for people who arrived from a custom page

### After Play Console exists

**[Fact]** From June 2026, Play’s primary store-listing metrics are unique Install, Open, or Pre-register clicks, and click-through rate. Store listing acquisitions remain available in Statistics and exports. Store listing visitors are users who visited the listing and did not already have the app on any device. Source: https://support.google.com/googleplay/android-developer/answer/9859173?hl=en

Read, by country, language, and search term:

- listing visitors
- install clicks and CTR
- acquisitions
- search terms
- crash and ANR rates, because Play search uses app experience

Do not compare Apple conversion rate with Play CTR as if they were the same formula.

### Planning rules, not benchmarks

These are decision rules for this product. They are not published category conversion rates.

- If Turkey listing CTR is weak and the Turkish screenshots were machine-translated, fix the language before buying traffic.
- If page conversion is acceptable and day-7 return is weak, stop listing tests and fix the daily loop.
- If search impressions stay near zero after the listing is complete, the problem is discovery, not screenshot color.

## 11. Policy risks specific to this product

| Risk | Rule | Mitigation |
| --- | --- | --- |
| Keyword stuffing or competitor names | Apple 2.3.7; Play metadata policy | Short keyword list of job words only |
| Misleading alarm claim | Accurate metadata; reminder spike still undone | Say reminder |
| Paywalled feature shown as free | Apple 2.3.2 | Screenshots match the free tier |
| Health implication from water or exercise habits | Privacy and health-data caution in the decision files | Do not use Health & Fitness as the primary category; keep medication and cycle out |
| Calendar data in screenshots or analytics | Privacy label and minimization | Fictional sample day |
| Incentivized ratings | Apple and Play | System prompts only |
| Unreviewed Turkish | Play translation guidance; Apple localization guidance | Fluent review before submit |
| Exact-alarm permission copy | Play exact-alarm policy, already recorded in the technical brief | Do not claim Play will grant `USE_EXACT_ALARM` |

## 12. What this brief does not establish

- Keyword volume or difficulty
- This product’s conversion rate
- Whether Turkish store search prefers “alışkanlık”, “yapılacaklar”, or English loanwords
- Google Play checkout prices
- Featuring, Editors’ Choice, or chart entry
- Paid acquisition payback

Those remain unknown until console data, a keyword tool with a named method, or a live listing exists.

## 13. Recommended next store actions

These actions follow validation. They do not authorize a build.

1. Keep the landing-page promise identical to the later store promise: typed day, reminders, miss recovery.
2. Lock a distinctive brand name under 30 characters before writing final metadata.
3. Have a fluent Turkish speaker rewrite the Turkish name, subtitle, short description, and screenshots.
4. After a build is approved, prepare fictional Today screenshots before any pre-order or pre-registration.
5. Use pre-registration or pre-order only when the listing matches the app that will ship.
6. After launch, read search terms and conversion by storefront before any paid test.
7. Ask for a rating only after a completed day action.

## 14. Claim log

| Claim | Tag | Source | Date |
| --- | --- | --- | --- |
| App Store name and subtitle limits are 30 characters; keywords are 100 characters | Fact | Apple product page and search pages | 2026-12-24 |
| Play title limit is 30 characters; short description limit is 80; full description limit is 4,000 | Fact | Play listing best practices and preview-asset help | 2026-12-24 |
| Apple search uses title, subtitle, keywords, primary category, downloads, ratings, and reviews | Fact | https://developer.apple.com/app-store/search/ | 2026-12-24 |
| TickTick US App Store subtitle is “Task remind, planner,countdown”; rating 4.9 from 48K | Fact | US App Store listing | 2026-12-24 |
| Structured US App Store subtitle is “Visual Calendar for Routines”; rating 4.8 from 170K | Fact | US App Store listing | 2026-12-24 |
| Todoist US App Store subtitle is “Task manager & Reminders” | Fact | US App Store listing | 2026-12-24 |
| Turkey App Store names and subtitles for TickTick, Todoist, Structured, Routinery, Fabulous, and Google Calendar remained English on the opened pages | Fact | TR App Store listings | 2026-12-24 |
| Google Calendar Turkey App Store Productivity chart position was No. 33; TickTick No. 177; Structured No. 177; Todoist No. 180 | Fact, dated snapshot | TR App Store listings | 2026-12-24 |
| Fabulous Turkey App Store language list does not include Turkish | Fact | https://apps.apple.com/tr/app/fabulous-daily-habit-tracker/id1203637303 | 2026-12-24 |
| TickTick US Play short description is “Your second brain for organizing your life: to-do, calendar, reminder.” | Fact | US Play listing | 2026-12-24 |
| Todoist Turkey Play title is “Todoist: To do list ve Takvim” | Fact | TR Play listing | 2026-12-24 |
| HabitNow and Routinery Turkey Play reviews ask for Turkish language support | Fact, listing-visible reviews | TR Play listings | 2026-12-24 |
| Routinery Turkey App Store language list does not include Turkish | Fact | TR App Store listing | 2026-12-24 |
| Apple custom product pages: developers see a 2.5 percentage point average conversion increase versus a 1.6% default-page average | Fact, Apple published average | https://developer.apple.com/app-store/custom-product-pages/ | 2026-12-24 |
| App Store conversion rate is downloads and pre-orders divided by unique device impressions | Fact | App Store Connect metric definitions | 2026-12-24 |
| Play store-listing CTR is the share of listing visitors who click Install, Open, or Pre-register | Fact | Play Console acquisition help | 2026-12-24 |
| Keyword volume, this product’s rank, and this product’s conversion rate | Unknown | No console data and no keyword tool | 2026-12-24 |
| A typed-day listing will convert better than a generic planner listing | Hypothesis | Competitor listing language plus product decision | 2026-12-24 |
| Productivity is the accurate primary category | Hypothesis | Apple category definition and competitor categories | 2026-12-24 |

## 15. Handoff

- Product strategy already locked the narrower promise. This brief does not reopen all-in-one positioning.
- Financial modeling should continue to treat paid store ads as unsupported until retention is measured.
- UX research still needs the prototype tests in `GO-NO-GO-ANALYSIS.md`. Store screenshots cannot substitute for those tests.
- Implementation, if later approved, must keep privacy labels, reminder copy, and free-tier screenshots aligned with the shipped app.
