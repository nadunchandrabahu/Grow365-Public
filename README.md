<div align="center">

<img src="images/app-icon.png" alt="Grow365 app icon" width="112">

# Grow365: an engineering case study

**A subscription Bible study platform for iOS, Android and the web.<br>Designed, built, tested and shipped to both app stores by one developer.**

<a href="https://apps.apple.com/us/app/grow365/id6849816785"><img src="images/app-store-badge.svg" alt="Download on the App Store" height="46" align="middle"></a>
&nbsp;
<a href="https://play.google.com/store/apps/details?id=net.grow365.app"><img src="images/google-play-badge.png" alt="Get it on Google Play" height="68" align="middle"></a>

[Live website](https://www.grow365.net) · [Try a sample study](https://www.grow365.net/sample-study) · [Account portal](https://account.grow365.net) · [Contact me](#contact)

**Source code:** [grow365-main](https://github.com/nadunchandrabahu/grow365-main) (private)<br>
The link shows a 404 page without access. Potential employers and code reviewers can [ask me for access](#contact).

</div>

![Five app screens: the daily study, the study reader, streaks, a live group and prayer requests](images/app-overview.png)

> **About this repository.** Grow365 is a live commercial product, so its source code is in a [private repository](https://github.com/nadunchandrabahu/grow365-main). I grant access only to potential employers and code reviewers who [ask for it](#contact). This document covers the architecture, the decisions and the evidence behind them. Some implementation details are left out on purpose.

## At a glance

| | |
|---|---|
| **Product** | A daily Bible study with a journal, streaks, live study groups, moderation, notifications and subscriptions |
| **Status** | Live on the App Store and Google Play since December 2026 |
| **Timeline** | First commit on 21 November 2026; both stores live by 28 December 2026 |
| **App** | Expo SDK 58, React Native 0.88, React 19, strict TypeScript |
| **Backend** | Supabase: Postgres with row-level security, Auth, Storage, Realtime, 9 Deno Edge Functions, scheduled jobs |
| **Payments** | App Store and Google Play subscriptions through RevenueCat, enforced on the server |
| **Web** | A dependency-free static site, a self-service account portal and a price service covering about 175 countries |
| **Automated tests** | 2,250 app tests, 2,200+ database tests, 362 Edge Function tests, 70 web tests and 39 end-to-end flows |

**Short on time?** Read [the server-enforced paywall](#1-a-paywall-that-new-endpoints-cannot-bypass), [the bug that made 1.2 million calls](#the-bug-that-made-12-million-calls) and [how I verify work](#testing-and-verification).

## Contents

1. [Project overview](#project-overview)
2. [My role](#my-role)
3. [The challenge](#the-challenge)
4. [Architecture](#architecture)
5. [Technology decisions](#technology-decisions)
6. [Engineering deep dives](#engineering-deep-dives)
7. [Problems I had to debug](#problems-i-had-to-debug)
8. [Testing and verification](#testing-and-verification)
9. [Security and privacy](#security-and-privacy)
10. [Design and accessibility](#design-and-accessibility)
11. [The website](#the-website)
12. [Results](#results)
13. [What I learned](#what-i-learned)
14. [Links](#links)
15. [Contact](#contact)

---

## Project overview

Dr. Lou Fortier wrote a Bible study for every day of the year. Each one is published as its own Adobe Express web page. The content was strong, but a collection of web pages can't remind you to come back, remember what you have read, or give your church group somewhere to talk about it.

Grow365 turns that collection into a daily habit:

- **Read** yesterday's, today's and tomorrow's study in a native reader.
- **Reflect** in a private journal, with entries linked to studies.
- **Practise** by marking how you applied a study, privately or shared with a group.
- **Keep going** with reading streaks, milestones and a daily reminder.
- **Belong** to study groups with live discussion, questions and prayer requests.

## My role

I was the only developer on the project and worked directly with the content owner. I was responsible for:

- **Product:** turning conversations into a written spec with numbered rules, edge cases and acceptance criteria
- **Architecture:** the data model, access rules, API contracts and technology choices
- **App and backend:** 40+ screens, 35 database tables, 9 Edge Functions and 62 migrations
- **UI and UX:** the design system, eight themes, motion, accessibility and onboarding
- **Web:** the marketing site, account portal, invite links and price service
- **Release:** signing, store products, privacy declarations, review submissions and production rollout

**How I used AI.** I built Grow365 with an AI coding agent, Claude Code, and its commits are co-authored accordingly. I set the requirements, made the product and architecture decisions, approved anything that touched production, and tested on real phones. I also built a process that made the agent prove its work, which is described under [Testing and verification](#testing-and-verification).

## The challenge

The feature list looks familiar. These constraints made it difficult:

| Constraint | Why it was hard |
|---|---|
| **"Today" depends on where you are** | At one instant, users can be on three different calendar dates. Study access, streaks and group activity all depend on the right one. |
| **Access rules overlap** | A study can be open because of its date, because you interacted with it, or because it is a seasonal special. All of that also depends on your subscription. |
| **The content isn't mine to change** | Studies are live third-party web pages, but reading them must feel native and stay secure. |
| **Users publish content** | Both stores expect filtering, reporting, blocking and timely moderation. |
| **The two stores work differently** | Apple and Google structure trials and launch discounts in different ways. |
| **iOS without a Mac** | I develop on Windows, so there is no local iOS simulator or Xcode. |

## Architecture

One principle shaped the system: **the server decides who can see what, and the client displays what it is given.**

```mermaid
flowchart LR
    APP["Mobile app<br/>Expo + React Native"]
    CALLERS["Content sheet: signed studies<br/>RevenueCat: store webhooks<br/>Account portal: close or delete"]

    subgraph Supabase
        GATE["Request gate<br/>subscription check"]
        FN["Edge Functions<br/>verify every caller"]
        DB[("Postgres<br/>row-level security")]
    end

    OUT["Push and email"]

    APP <-->|data requests| GATE
    GATE <--> DB
    CALLERS --> FN
    FN <-->|"writes, events<br/>and scheduled jobs"| DB
    FN --> OUT
```

<sub>Simplified. Auth, Storage, Realtime and the separate price service are left out for clarity.</sub>

**Inside the app**, code is organised by feature. Each feature owns its components, API hooks and tests, and route files stay thin. Server data lives in TanStack Query, and the small amount of client-only state lives in Zustand. All date logic goes through a single module, so tests can control the clock.

**Across environments**, there are three separate backends: a local Docker stack for automated tests, a cloud project for development phones, and production. Development, preview and production builds have different app identifiers, so all three can sit on one phone.

## Technology decisions

I kept a decision log throughout the project. Each entry records the choice, the alternatives, the cost and what would make me reconsider.

### Mobile: Expo and React Native

| Option | Assessment |
|---|---|
| **Expo (chosen)** | One TypeScript codebase, cloud iOS builds from Windows, and mature libraries for web content, push, secure storage and purchases |
| Flutter | A capable option, but it adds a second language and fits less well with my existing Expo and Supabase experience |
| Swift and Kotlin | The most platform control, at the cost of two codebases and a Mac for iOS |

**The trade-off:** I couldn't run iOS locally, so iPhone testing relied on TestFlight builds and written device checklists. I also used development builds instead of Expo Go, because they behave like the app that ships and support custom native modules.

### Backend: Supabase and Postgres

| Option | Assessment |
|---|---|
| **Supabase (chosen)** | The data is relational and the access rules are subtle. Row-level security keeps the rules beside the data, where they can be tested directly |
| Firebase | A document database makes date-based and interaction-based access awkward, and per-read pricing is harder to predict |
| Convex | An excellent developer experience, but access rules would live in application code instead of tested database policies |

**The trade-off:** more logic lives in SQL, which demands more discipline. I accepted that and gave the database its own large test suite.

### Study reader: a controlled web view

| Option | Live content | Feels native | Decision |
|---|:---:|:---:|---|
| **Native screen around a web view** | Yes | Yes | **Chosen** |
| In-app browser tab | Yes | No | Visibly a browser |
| PDF or copied content | No | Yes | Goes stale whenever the author edits a page |
| Adobe's embed code | No | No | Only a preview card that links out |

I tested this with a prototype before committing to it. The prototype ruled out Adobe's simpler "static" page mode, which didn't respond to touch scrolling on Android and used about 60% more data on a first open.

### Subscriptions: RevenueCat plus a server-side check

| Option | Assessment |
|---|---|
| **RevenueCat with Postgres enforcement (chosen)** | RevenueCat handles receipts, renewals and both stores. My database makes the final access decision |
| RevenueCat's SDK alone | Quicker to build, but the phone would be deciding who gets access |
| A direct integration with each store | Full control, but two receipt systems to build and maintain |

### Smaller decisions

| Area | Chosen | Instead of | Why |
|---|---|---|---|
| Styling | StyleSheet and typed design tokens | NativeWind, Tamagui | Fewer build-time parts to break during SDK upgrades, and simple multi-theme support |
| App state | TanStack Query and Zustand | One global store | Most state is cached server data, which needs invalidation and retries more than reducers |
| Daily reminder | Local notification | Server push | Free, private and works offline |
| Facebook sign-in | Browser OAuth with PKCE | Facebook SDK | No extra native SDK or tracking concerns |
| File storage | Supabase Storage | Google Drive | A CDN with access rules, and no Google credentials on the server |
| Content entry | Google Form and Sheet | Custom admin panel | The content team already knew the tools, and there was less to build and secure |
| Home carousel | Reanimated scroll view | Native pager | I started with the pager, then replaced it when the design needed neighbouring cards to peek in |

## Engineering deep dives

### 1. A paywall that new endpoints cannot bypass

The whole app requires a subscription, but some actions must always work: signing in, subscribing, restoring a purchase, changing settings, reporting abuse and deleting an account.

The obvious approach was to add a check to each of roughly 60 endpoints. I rejected it because **a forgotten check fails open**. Instead, one gate runs before every data request, and only a short list of essentials is exempt.

```mermaid
flowchart LR
    R["Signed-in request"] --> E{"On the list of<br/>essentials?"}
    E -->|yes| OK["Continue to<br/>row-level security"]
    E -->|no| A{"Has access?"}
    A -->|yes| OK
    A -->|no| P["402 → app shows<br/>the paywall"]
```

Three details make this dependable:

- **A test reads the database catalog** and confirms that, without a subscription, exactly the listed essentials get through. A new endpoint is locked by default.
- **Realtime doesn't pass through the request gate**, so the read policies on content tables check access as well.
- **Webhooks are treated as a signal, not as truth.** When one arrives, the server fetches the customer's current state from RevenueCat. Late, duplicated or out-of-order events all lead to the same correct result.

**The two stores needed different offers.** Google can chain a free trial and a launch price in one offer. Apple allows one introductory offer per person in a subscription group, so on iPhone the trial is the introductory offer and the launch price is a promotional offer shown during the trial.

### 2. Getting "today" right everywhere

Studies open around the user's **local** date, repeat every year, and feed the streak count. A simple UTC comparison would be wrong for part of every day for most of the world.

- Access rules take the current time as an input, so every boundary can be tested with a fixed clock.
- Tests cover UTC+14, UTC−10, daylight-saving changes and leap days.
- A streak counts days that *had* a study. A day with nothing published doesn't break it.
- Reading yesterday's study this morning counts for yesterday, which feels fair to users.

A sample of the streak specification, which is also the test table:

| Studies completed (today is the 18th) | Today done? | Streak |
|---|:---:|:---:|
| 17, 18 | Yes | 2 |
| 16, 17 | No | 2, still alive until the day ends |
| 15, 17, 18 | Yes | 2 |
| 16, 18, with nothing published on the 17th | Yes | 2 |

### 3. Making third-party web pages feel native

The reader hosts pages I don't control, so I treat them as untrusted:

- Only the chosen study can load in the main frame. Other links open outside the app.
- No tokens, user details or app data are ever passed into the page.
- Messages from the page are checked for sender and shape, and anything unexpected is ignored.

The interface is native: a cover screen while the page loads, controls that slide away for full-screen reading, and offline and error states. The page's "finished loading" event could take 30 to 60 seconds because of images and trackers, so the app reveals the study at its first real content instead.

### 4. A content pipeline for non-technical editors

```mermaid
sequenceDiagram
    actor Editor as Content team
    participant Sheet as Google Sheet
    participant Script as Apps Script
    participant Fn as Edge Function
    participant DB as Postgres and Storage

    Editor->>Sheet: Submit the form or edit a row
    Sheet->>Script: Trigger
    Script->>Fn: Study details, signed with HMAC
    Fn->>Fn: Check signature, age and content
    Fn->>DB: Save the study and its cover
    Fn-->>Script: Result
    Script-->>Sheet: "Saved", or a plain-language error
```

Editors work in a tool they already know, and errors appear beside the row that caused them. Google holds one narrow, replaceable signing secret and never a database credential.

### 5. Community features with safety built in

![Content filtering, moderation, invites, report outcomes and account closure](images/safety-and-community.png)

Groups have owners, admins, members, optional passwords, live updates, unread counts and QR invites. Safety was part of the same design:

- **Filtering that understands context.** It catches disguised spellings and harmful links, but allows Scunthorpe, "the cock crow" and other ordinary or biblical wording. Words about abuse and self-harm are never blocked, because people need to be able to ask for prayer.
- **Fast feedback with server authority.** The phone warns while you type and the database makes the final decision. Shared test cases keep the two in step.
- **Moderation that closes the loop.** Reports are grouped by item, reporters hear the outcome, and authors are told when their post is removed.
- **Privacy by default.** Moderation emails contain counts, never names or reported words.

### 6. Account deletion that people can trust

Deletion touches group ownership, other people's replies, uploaded files, Apple sign-in tokens and active subscriptions. Users can choose between two paths:

- **Close the account:** it is hidden immediately and can be restored for 30 days before permanent deletion.
- **Delete everything now:** it takes effect straight away.

Both require a code sent by email, so a stolen password isn't enough to destroy an account. Groups pass to the most suitable remaining member. The same backend serves the app and the web portal, so people can delete their account without reinstalling.

## Problems I had to debug

### The bug that made 1.2 million calls

**Symptom:** a tester said every build felt slow, although frame rendering was healthy.

**Investigation:** database statistics showed that one function, which registers a phone for notifications, had been called **1,222,110 times**. The next busiest app call had about 790.

**Cause:** the notification library announces the device token every time it is fetched. My code treated each announcement as a new token and fetched it again, creating a loop that ran about ten times a second.

**Why the tests missed it:** my mock was better behaved than the real library.

**Fix:** only a token that has actually changed now counts as a renewal. I first corrected the mock, and the new test then reproduced **1,002 registrations in one simulated second**. With the fix, there is one per app opening, which I confirmed on a real phone.

### Group feeds: 141 ms to 2.4 ms

A performance review with 2,000 posts in a group showed that the access policy ran several functions *for every row*, before sorting and limiting the results.

I rewrote the policy so that membership is worked out once per query, with the same rules.

| Local benchmark, 2,000 posts | Before | After |
|---|---:|---:|
| Newest page | 141 ms | **2.4 ms** |
| Older page | 72 ms | **0.5 ms** |

In the app, I cut loading a page of posts from four sequential steps to two, and started loading a group's posts the moment a finger touches its tile. New tests proved that each access rule still let in and kept out the right people.

### Google sign-in that failed without an error

In a production smoke test on Android 17, choosing a Google account did nothing. The authentication logs showed that no request had ever arrived, so the failure was on the phone.

By inspecting the installed app's certificates, I found that Google Play signs with several keys and that Android 17 reports a newer post-quantum one. That certificate wasn't registered with Google. Device logs then led to a second cause: a typo in a package name. Google's library reported both as "cancelled by the user", which is why nothing appeared on screen.

### Push notifications that reached only some phones

Some testers never received notifications, but the logs gave only a generic credentials error. I improved the logging to record the affected platform and the provider's explanation, without recording any device tokens. The cause was a missing push key for one build variant. The next notification reached every registered phone.

## Testing and verification

Each layer catches problems that the others can't.

| Layer | Tools | What it proves | Size |
|---|---|---|---:|
| App logic and screens | Jest, React Native Testing Library | Behaviour, states and wording | 2,250 tests |
| Database | pgTAP | Access rules, including who must be refused | 2,200+ tests |
| Edge Functions | Deno | Validation, authentication and failure handling | 362 tests |
| Web | Node's test runner | Account flows, links, prices and secret scanning | 70 tests |
| End to end | Maestro on Android | Real journeys, with light and dark screenshots | 39 flows |
| Real devices | Written checklists | Purchases, push, VoiceOver, TalkBack and feel | Before release |

Practices I would bring to a team:

- **Test the refusal, not just the success.** Row-level security usually fails by returning nothing, so tests check exact row counts for other users, non-members and signed-out visitors.
- **Test the tests.** For critical rules, I deliberately broke the code to confirm that a test noticed.
- **Fail when something is untested.** A script stops the build if a database table, function or storage bucket isn't named in any database test.
- **Keep evidence.** Every task has a log entry with commands, results, screenshots and an honest list of what was *not* verified.

### Guardrails for AI-assisted development

AI makes it easy to produce code quickly, and just as easy to produce confident mistakes. My workflow assumed that both would happen:

```mermaid
flowchart LR
    S["Spec and<br/>acceptance criteria"] --> T["Failing test"]
    T --> I["Implementation"]
    I --> G{"Automatic gate<br/>types, lint, tests"}
    G -->|fails| I
    G -->|passes| V["Independent<br/>verifier"]
    V -->|problems found| I
    V -->|passes| D["My check on<br/>a real phone"]
    D --> R["Done, with<br/>evidence logged"]
```

- The agent was blocked from finishing while the fast checks were failing.
- At major milestones, a separate read-only reviewer re-ran the checks and looked for weak tests. It **failed the work several times**, and those findings were fixed or tracked before the task was closed.
- Skipping or weakening tests was forbidden, and cloud changes needed my approval.

## Security and privacy

- **Row-level security on every table**, with privileged functions kept in a schema the API doesn't expose.
- **Sessions encrypted on the device** using native AES-GCM, with the key held in the iOS Keychain or Android Keystore.
- **No secrets in the app.** It checks its configuration at startup and refuses a secret key supplied by mistake.
- **Minimal crash reports.** User identity, screenshots, request contents and URL parameters are left out, and JavaScript errors are scrubbed of emails and tokens.
- **Contextual permissions.** The app asks for notifications or the camera only when a feature needs them. Choosing a photo needs no storage permission.
- **A hardened account portal** with a strict content security policy, clickjacking protection and a build that stops if it finds a secret.

## Design and accessibility

![The home screen in the Light, Olive, Retro, Starlight, Vineyard and Sage themes](images/themes.png)

- **Eight themes from one token system.** Colours are named by purpose, and automated tests check their contrast.
- **Large text is tested.** Key screens have end-to-end runs at 200% font size.
- **Screen readers are supported.** Interactive elements have clear labels, checked with VoiceOver and TalkBack. The reader's controls don't auto-hide while a screen reader is active.
- **Motion has a purpose** and respects the system's Reduce Motion setting.
- **Every screen plans for bad days**, with loading, empty, error and offline states.

## The website

![The Grow365 home page and the account deletion portal](images/website.png)

The web presence is three small, separately deployed sites. An upload to one can't affect the others, and store credentials never sit beside a sign-in page.

### Marketing site

| Option | Assessment |
|---|---|
| **Static HTML, CSS and JavaScript with a small Node build (chosen)** | Mostly text and images, with no runtime dependencies, very little to maintain, and hosting almost anywhere |
| Next.js or another React framework | Excellent for dynamic products, but unnecessary JavaScript and upkeep for these pages |
| A visual site builder | Quick to edit, but with less control over builds, automated checks and legal wording |

The build is stricter than the technology suggests. It fails on broken links, missing image descriptions, duplicate titles, invalid search data, and **any legal text that differs from its approved source**. Scroll effects use no library, never take over scrolling, and fall back to a normal page for reduced motion or no JavaScript.

### Account portal

Google Play requires a way to request account deletion without the app. Instead of a contact form, I built a self-service portal that uses the same backend as the app. It also handles group invites: a link opens the app if it is installed, or a helpful page with store links if it isn't.

### Local price service

App stores set different prices in each country, so a fixed dollar price on the website would mislead most visitors. A scheduled function reads both stores daily, and the site shows the visitor's local price.

It is designed to fail safely. If a store can't be reached, the last good prices remain for up to 14 days, and then the site returns to its standard US prices.

## Results

- **Live on both stores.** The iPhone app launched first, and Google Play followed on 28 December 2026.
- **Working subscriptions** on both platforms, with free trials, launch offers and restore.
- **A complete product:** app, backend, website, account portal, content pipeline, moderation tools and legal pages.
- **Verified end to end.** All 39 end-to-end flows passed in the last full run before store submission.

Grow365 has only just launched, so I'm not quoting adoption figures yet. I'll add downloads, retention and crash-free rates once there is enough data to be meaningful.

## What I learned

- **Put important rules where they can't be skipped.** Moving access decisions into the database made the app simpler and safer.
- **Mocks should copy a library's bad habits.** My most expensive bug hid behind a mock that was too polite.
- **Measure before optimising.** An app that "felt slow" was rendering perfectly well. The real cause only showed up in database statistics.
- **Store compliance is product design.** Deletion, moderation and pricing rules shaped the architecture, so reading them early saved rework.
- **AI raises the value of good engineering.** Clear specs, strong tests and careful review mattered more, not less.

**What I'd do next:** run iOS end-to-end tests on cloud Macs, move the test suites into hosted CI, reduce test timeouts on a heavily loaded machine, and use real usage data to guide the roadmap.

## Links

| | |
|---|---|
| **iPhone** | [Grow365 on the App Store](https://apps.apple.com/us/app/grow365/id6849816785) |
| **Android** | [Grow365 on Google Play](https://play.google.com/store/apps/details?id=net.grow365.app) |
| **Website** | [www.grow365.net](https://www.grow365.net) |
| **Sample study** | [Read one without an account](https://www.grow365.net/sample-study) |

## Contact

I'm happy to walk through the architecture, the code or any of these decisions in an interview.

- **Email:** [nadun.c.97@gmail.com](mailto:nadun.c.97@gmail.com)
- **Phone:** [+61 431 000 674](tel:+61431000674)

---

<sub>Test counts are from December 2026. Study content belongs to its author. App Store and the Apple logo are trademarks of Apple Inc. Google Play and the Google Play logo are trademarks of Google LLC.</sub>
