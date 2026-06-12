# PRD: Little Weekends V1
*Last updated June 2026 · Status: scope locked, entering build*

Little Weekends is a mobile web app for Austin parents of toddlers. It shows a short, curated list of things to do this weekend: outings filtered for nap windows, heat, age fit, and cost, plus skill-building activities to do at home when going out isn't an option. The initial audience is a single friend group of about six households. This PRD draws on structured discovery with the founding user (an Austin parent of a 21-month-old) and competitive research across local and national kid-activity products (doc 05).

## Summary

This initiative builds Version 1 of Little Weekends. The problem is weekend-planning friction. Parents of toddlers keep going back to the same park, and it's rarely because they love that park. Discovering new, age-appropriate options takes effort, and no existing tool filters for the logistics that actually decide a toddler's day: nap windows, heat, stroller access, how long an outing takes. This project aims to get Saturday-morning planning under 2 minutes, increase activity variety for participating families, and sustain a weekly-fresh list that the friend group opens without prompting.

## What problem is this solving?

Finding weekend activities for a toddler in Austin today means scanning an all-ages event firehose (Do512 Family), stale listicles (Mommy Poppins), scattered newsletters (Macaroni KID), or a Facebook group whose search barely works. None of them answer the question a parent actually has on Saturday morning: what works for a 21-month-old between 8:30 and 11:30, given a forecast of 101°F? The decision lands at the worst possible moment, kid awake at 6:45, parent on a first coffee, and the family defaults to the same park again. There is a second failure mode as well. When heat or rain or a blown nap kills the outing, there is no fallback plan, and the day dissolves into screen time and guilt.

In their own words: one parent said, "We end up at the same park every single weekend. Not because we love it, but because finding something new that actually works for this age and the nap is more work than I have energy for on a Saturday morning."

## Is this problem worth solving?

Scale should be stated honestly: this is a personal-scale product for about six households, so value is measured in family time rather than revenue. The evidence so far:

* Structured discovery with the founding user identified "finding ideas at all" as the #1 pain, ahead of logistics-filtering and coordinating with friends.
* Competitive research (doc 05) found no product that combines toddler-logistics filtering with at-home toddler activities. The two unique rows in the feature comparison are nap-window framing and heat awareness. The gap is real.
* Austin makes the problem worse. From June through September, daytime highs make a large share of the year hostile to default outdoor plans, which raises the value of indoor and water filtering and of at-home fallbacks.
* Known caveat: the pain is validated with n=1. The decision was to build first and interview after the friend group has used V1, because at this scale a working link produces better evidence than hypothetical questions. The interview plan is doc 01.

## Success: How do we know if we've solved this problem?

* The founding user plus at least 3 friend households open the app on 2 consecutive weekends without being prompted, within the first month.
* At least 1 activity per weekend actually happens because of the app, tracked informally through the group chat.
* At least 1 at-home activity tried per household in the first month.
* Saturday-morning planning time drops under 2 minutes, self-reported.
* The strongest qualitative signal: a friend asks "can you add X to the app?" That means the app is being treated as a real tool.

## Audience: Who are we building for?

* **Nap-window planners (primary segment, doc 02):** Austin parents of roughly 12-to-36-month-olds. One midday nap rules the day, so the usable windows are about 8:30 to 11:30am and 3:30 to 6pm. Planning happens Friday night or Saturday 7am with 90 seconds of attention. The reference user's kid is 21 months as of June 2026.
* **Friend-group households:** same segment, zero tolerance for signup friction. They get a URL in the group chat. If it asks them to register, they're gone.
* **The curator:** a single person refreshes content weekly. The refresh workflow is a first-class user experience. If it takes more than 10 minutes, the product dies of staleness.

## Potential Solutions & Assessment

Several approaches were evaluated for getting trustworthy, toddler-filtered activity content in front of the friend group.

**1. Live event aggregation (scrape or ingest Do512, Eventbrite, library calendars) - Discarded**

* Description: Automatically pull kid events from local sources into a unified, always-fresh feed.
   * Auto-freshness: no weekly human effort; events appear as sources publish them.
   * Broad coverage: catches one-off events a human curator might miss.
* Why it was discarded?
* Fragility: scrapers break silently whenever a source changes its page structure, and APIs for local kid events are sparse to nonexistent. For a side project, silent breakage means an app that looks confident while showing stale data, which is worse than one that's honestly dated.
* Wrong content shape: most toddler activities aren't events. Splash pads, trails, play gyms, and library open hours don't live in event feeds. An aggregator would over-index on ticketed events, which skew older than 36 months.
* Effort/benefit mismatch: weeks of pipeline engineering to serve six families. The fields the product differentiates on (nap window, stroller access, mess level) don't exist in any source; they require judgment regardless, so the pipeline wouldn't remove the human step anyway.

**2. Pure personal library (parents add everything manually) - Discarded**

* Description: A shared, structured place where parents enter activities they know about; the app is a viewer over community-entered data.
   * Zero data-quality risk, since every entry is vetted by an actual parent.
   * Community ownership: families invested because the content is theirs.
* Why it was discarded?
* Empty-app problem: day one has nothing in it, and discovery identified "finding ideas at all" as the #1 pain. This option solves capture while leaving discovery unsolved.
* Contribution reality: in a six-family group, one person would realistically end up doing all the data entry, which amounts to a spreadsheet that didn't need an app built around it.

**3. Native iOS/Android app - Discarded**

* Description: Distribute through app stores for home-screen presence and push notifications.
* Why it was discarded?
* Cost and friction: $99/yr for an Apple developer account, app review delays on every content or UI change, and friends have to install something. For a product distributed through a group-chat link, install friction is fatal.
* No needed capability: a mobile web page with Add-to-Home-Screen delivers the same daily experience for this use case. Push notifications are the one real native advantage, and they're out of scope for V1 anyway.

**4. Saved/capture tab (stash ideas from texts and Instagram) - Deferred to V1.5**

* Description: A quick-add tab where a parent pastes a link or note in under 10 seconds, so ideas discovered elsewhere stop dying in the group chat.
   * Soft capture: paste a URL or a free-text note, with an optional tag.
   * Resurfacing: saved items appear alongside the weekly list during planning.
* Why it was deferred?
* Sequencing: V1 should prove the discovery loop first. Capture is a second behavior with its own adoption risk, and stacking two unproven behaviors in one launch muddies the signal.
* Doing it right requires a backend. The V1-feasible version (per-device localStorage) silently loses data on device change and can't be shared between spouses. Shipping a flaky version would poison the feature's reputation before it had a chance. V1.5 does it properly with Supabase on the free tier, if post-launch interviews (doc 01) confirm the lost-ideas pain across the friend group rather than a single user.

**5. AI-curated weekly list plus at-home activity library, served as a static web app - Chosen Solution**

* Description: Claude, with web search, acts as a research assistant in a weekly curation ritual capped at 10 minutes, producing a structured `activities.json`; a single-file web app renders it as two tabs.
   * This Weekend layer: 8 to 10 Austin outings mixing evergreen places (splash pads, parks, play gyms) with time-sensitive items (storytimes, markets, special events). Every card carries the toddler-logistics fields.
   * At Home layer: about 15 evergreen skill-tagged activities using household materials only, with 5 rotating as "featured" each week so the tab never feels static.

## Chosen Solution and Rationale - AI-Curated Static Web App

After evaluating the options, the AI-curated static approach was selected: a weekly human-approved refresh, structured toddler-logistics data, and zero-backend delivery.

Why this solution was chosen:

1. **It solves both validated pains.** Discovery gets the curated weekly list; the weather-and-nap fallback gets the at-home tab. Option 1 solved only freshness and option 2 solved only capture.
2. **Reliability through boring technology.** A static HTML file and a JSON file cannot break at 7am on a Saturday. No servers, no database, no API quotas, no scraper rot. The only moving part is the weekly ritual, and when that fails it fails visibly, as a stale "last updated" date, rather than silently.
3. **The differentiation lives in the data model, not the code.** Nap-window, setting, stroller, mess-level, and skill tags are judgment fields that no competitor's feed has (doc 05). AI-assisted curation produces them cheaply. Aggregation never could.
4. **Cost efficiency.** $0/month to operate on GitHub and Vercel free tiers. No paid APIs, and the only signups required are those two free accounts.
5. **Friend-proof distribution.** One URL, no signup, loads in under 2 seconds, installable to the home screen. It matches how the group already shares things, which is the group chat.
6. **An honest scalability story.** This does not scale past a handful of cities or thousands of users, and it doesn't need to. There is a clear upgrade path (V1.5 Supabase for saves, V2 multi-city JSON) if reality ever demands one.

## Core Features

**1. This Weekend tab - curated outings**

* 8 to 10 Austin activities, refreshed weekly; a blend of evergreen places and this-weekend-only items.
* Every card: name, a one-line toddler take ("shaded, fenced, fine for 18mo+"), age fit, setting (indoor/outdoor/water), cost, area of town (N/S/E/W/Central), time needed, stroller-friendly, nap-window fit, and a link to the official page for hours and closures.
* Filter chips: Indoor · Outdoor · Water · Free · Morning-nap-friendly. Paid activities are included by default and the Free chip excludes them (decision, June 2026).
* Heat banner: when the weekend forecast is 95°F or above, a banner appears and the default sort favors water, indoor, and early-morning items.
* Objective: a parent picks one viable activity in under 90 seconds.

**2. At Home tab - skill-building family activities (key differentiator)**

* Evergreen library of about 15 activities for the 12-to-36-month range; 5 "featured this weekend" rotate weekly.
* Every card: name, a how-to in 3 steps or fewer, a skill tag (sensory · fine motor · gross motor · language · music · art · practical life), mess level (low/med/high), time needed, and materials. Household items only. If a card needs a shopping trip, it doesn't ship.
* Family-together framing: every activity is something parents and toddler do jointly, not content that parks the kid.
* Filter chips: skill tag · Low mess.
* Objective: when an outing dies, the fallback plan is one tap away.

**3. Weekly refresh pipeline (curator-facing)**

* A Cowork session where Claude searches Austin weekend events and the forecast, verifies time-sensitive items against official pages, merges them with the evergreen library, rotates the at-home featured five, and rewrites `activities.json`.
* Approval gate: the curator skims the proposed list before anything deploys. Claude drafts; the curator decides what ships.
* Objective: total curator effort stays at or under 10 minutes a week, and a visible "last updated" date keeps any staleness honest.

**4. Zero-friction delivery**

* A single HTML file plus `activities.json` on GitHub, auto-deployed by Vercel on every push. One stable URL, Add-to-Home-Screen support, sub-2-second load on a phone, and no signup surface anywhere in the product.

## Data Flow & Interaction Between Layers

* Step 1 - Research (Fridays): Claude pulls Austin weekend candidates (seasonal events, storytime schedules, market dates) via web search and checks the weekend forecast.
* Step 2 - Verification: time-sensitive items get checked against official pages for dates, hours, and closures. Every card must carry a source link. Evergreen items get a lightweight staleness check when they rotate in.
* Step 3 - Assembly: verified items merge with the evergreen outing library, get scored against the segment defaults (age fit 12-36mo, nap windows, the forecast), and trimmed to 8-10. The at-home featured five rotate.
* Step 4 - Approval: the curator reviews the draft list in plain language and edits or vetoes items.
* Step 5 - Deploy: the approved JSON is pushed to GitHub, Vercel auto-deploys in about 30 seconds, and users' phones show the new week.

**Example workflow (user side, Saturday 7:02am):**

1. Open (0-2s): the parent taps the home-screen icon; the app loads with this week's list.
2. Orient (2-10s): the heat banner says "101°F Saturday - water & indoor picks first," and the list is already sorted that way.
3. Filter (10-30s): the parent taps "Water" and "Free" and gets three splash pads with shade notes and stroller flags.
4. Decide (30-90s): the parent picks the one 12 minutes away that fits the morning nap window, then taps through to the official page to confirm it's open.
5. Fallback (any time): the nap implodes at 9am, so the parent opens the At Home tab, taps "Low mess," and lands on contact-paper window art. The materials are already in the junk drawer.

## Build phase to add details on

* Final visual design: 2-3 mockup directions for review before implementation.
* Exact filter-chip interaction (single vs. multi-select) and empty-state copy.
* Seed content: about 25 verified Austin outings plus 15 at-home activities, reviewed before launch.
* Vercel vs. Netlify final call. They're functionally identical for this product; the choice just needs to be made.

## Expected Outcomes

* Planning time: the Saturday-morning decision drops under 2 minutes, from 20+ minutes or giving up.
* Variety: at least 1 new-to-the-family activity per month per household.
* Adoption: 4 or more households using the app across 2 consecutive weekends in month one.
* Operational: the weekly refresh stays at or under 10 minutes of curator time.

Disclaimer: these targets are directional. They were set for a personal-scale product with no baseline instrumentation in V1, and adoption signals come from the group chat and conversation rather than analytics.

## Risks and Mitigation

| Risk | Description | Mitigation strategy |
|---|---|---|
| Staleness kills trust | One skipped refresh and the app shows last week's events | Ritual capped at 10 minutes; Claude can draft the refresh on a Friday schedule; the "last updated" date makes a miss visible instead of hidden |
| Wrong info (closed venue) | A curated card sends a family to a closed splash pad | Every card links to the official source; time-sensitive items are web-verified in Step 2; nothing ships without curator review |
| Friends never open it | The weakest assumption; the link competes with inertia | Friday group-chat share ritual; sub-2s load; zero signup; if the 2-consecutive-weekends metric fails, the doc 01 interviews run to find out why |
| Curator fatigue | Motivation fades by month two | The pipeline is designed so Claude does most of the work; if a week is skipped, evergreen items stay valid and the product degrades gracefully |
| At-home content feels generic | The "Pinterest already has this" reaction | Strict constraints: household materials only, 3 steps max, skill tags specific to 12-36 months, weekly rotation |

## Open Questions

1. Share ritual: should the link be posted to the group chat every Friday evening, or is organic re-visiting enough? Decide after week 2 of usage.
2. Weather data: V1 hardcodes the heat banner during the weekly refresh. Should V1.5 pull a live forecast API instead?
3. At-home content sourcing: AI generation with curator review is the plan. Is a second reviewer (one friend is a teacher) worth adding for the skill tags?
4. Saved tab trigger: what interview evidence brings capture back in V1.5? Proposed bar: 3 or more of 5 friends independently describing the lost-ideas pain.
5. Measurement: is informal group-chat tracking enough, or is a privacy-light counter like Vercel analytics worth adding to see whether anyone opens the app at all?

## Decisions log (June 2026)

1. Name: **Little Weekends**. Rejected ATX Tot Weekends; runner-up was NapGap, which sounds like a sleep app.
2. Paid activities included by default, with a Free filter chip.
3. Build first; the interview script (doc 01) runs after the friend group has used V1.
4. At Home tab added as the key differentiator. Saved/capture cut from V1 and deferred to V1.5, gated on interview evidence.
5. Platform: mobile web app via shared link, no accounts, GitHub + Vercel free tier.
