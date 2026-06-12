# Solution Design & Technical Spec — V1

## Complexity rating: **Simple**
One static web page + one data file + free hosting. No servers, no database, no accounts. Deliberately boring technology — the value is in the curation, not the code.

## Architecture in plain English
Think of it as a digital fridge magnet board that I restock weekly.

1. **The app** — a single HTML file (HTML + CSS + JavaScript together). It renders two tabs (This Weekend / At Home), filter chips, and activity cards. Mobile-first, installable to home screen. No saved-ideas feature in V1 (owner cut, June 2026) — means no localStorage dependency at all.
2. **The data** — `activities.json`, a structured list of activities. The app reads this file. Separating data from app means weekly refresh never touches code.
3. **Hosting** — GitHub (stores the files) + Vercel or Netlify free tier (serves them at a URL). Every time the data file is updated and pushed, the site redeploys itself in ~30 seconds.

```
[Mounika + Claude, weekly] → update activities.json → push to GitHub → auto-deploys → friends' phones
```

## The weekly refresh ritual (≤10 min)
Saturday-list goes stale = product dies, so this is the most important operational design:
1. Open a Cowork session in this project folder; say "refresh this weekend's list."
2. Claude web-searches Austin weekend events/seasonal items (farmers markets, library storytimes, special events), checks the weather, merges with the evergreen library (parks, splash pads, indoor gyms), and rewrites `activities.json`.
3. Mounika skims the 8–10 items (owner approval), then pushes — or Claude prepares the commit and she clicks deploy.
Optionally this becomes a scheduled task later (Claude drafts the refresh every Friday automatically).

## Data model (`activities.json`)
Each activity:
```json
{
  "name": "Liz Carpenter Splash Pad",
  "blurb": "Fenced-ish, shaded seating, gentle jets — fine for 18mo+ with supervision",
  "ageFit": "12-48mo",
  "setting": "water",            // indoor | outdoor | water
  "cost": "free",                 // free | cheap (<$10) | paid
  "area": "Central",              // N | S | E | W | Central
  "timeNeeded": "1-2 hrs",
  "stroller": true,
  "napWindow": "morning",        // morning | afternoon | either
  "link": "https://...",          // official page for hours/closures
  "type": "evergreen"             // evergreen | thisWeekend | atHome
}
```

At-home activities (`"type": "atHome"`) use additional fields instead of area/stroller/link:
```json
{
  "name": "Contact paper window art",
  "blurb": "Stick contact paper to the window sticky-side out; toddler presses on leaves, tissue paper, pom-poms",
  "skill": "fine-motor",         // sensory | fine-motor | gross-motor | language | music | art | practical-life
  "mess": "low",                 // low | medium | high
  "materials": ["contact paper", "tissue paper or leaves"],
  "steps": ["Tape contact paper to window, sticky side out", "Hand over bits to stick", "Admire the gallery"],
  "timeNeeded": "20-30 min",
  "type": "atHome"
}
```
Complexity rating after this addition: still **Simple** — one more tab and a second card layout, same single-file architecture.

## Tools & accounts required
- **GitHub account** (free) — you likely need to create one; stores the project.
- **Vercel account** (free, sign in with GitHub) — hosting + auto-deploy.
- That's all. No paid services, no API keys, no Apple developer account.

## Decisions for the product owner before build
1. **Name + look**: working title "ATX Tot Weekends"; I'll propose 2–3 visual directions (color/typography) as mockups before building.
2. **Hosting choice**: Vercel (recommended) vs. Netlify — functionally identical for us.
3. **Seed content approval**: I'll draft the first ~25-activity evergreen Austin library (Zilker playground, Thinkery, splash pads, library storytimes, Mueller Lake Park, indoor gyms like Little Land, etc.) with current-info web checks; you review for accuracy before launch.

## Error & edge-case handling (Polish phase commitments)
Graceful empty states (no items match filters), offline-tolerant (last-loaded list still renders), broken-link tolerance (cards render without a link), and a visible "last updated" date so staleness is honest.

## Explicit V1.5 / V2 path
- V1.5: Saved/capture tab, built right — Supabase (free tier) for cross-device, shareable saved lists. Only if interviews/usage confirm the lost-ideas pain.
- V2: friend reactions ("we went, loved it"), weather-aware auto-sorting, second city.

## Honest limitations
- Curated ≠ live: a venue can close mid-week; cards always link to official pages.
- localStorage saves are lost if the browser data is cleared.
- Weekly refresh depends on the owner ritual; if skipped, the banner shows the stale date rather than pretending.
