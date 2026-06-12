# Segmentation — Weekend Toddler Planner

## Why segment at all (for a personal app)
Even with 5 users, building for "parents" produces a mushy product. Picking one primary segment decides what the default filters are, what the weekly list contains, and what we say no to.

## Segments considered

### S1 — Nap-window planners (PRIMARY)
Parents of kids ~12–36 months in Austin. One midday nap rules the day: usable windows are roughly 8:30–11:30am and 3:30–6pm. They want *one good idea per window*, pre-filtered for age, heat, and cost. Planning happens Friday night or Saturday 7am with a coffee in hand and 90 seconds of attention.
- Needs: fast scan, "works for a 21-month-old" confidence, indoor/water options June–Sept, free/cheap bias.
- Mounika and most of her friend group are here. **Build for this segment only in V1.**

### S2 — Preschooler activity maximizers (secondary, V2)
Kids 3–5, no nap constraint, longer outings, classes and events with start times. Needs calendars and booking links. Overlaps enough that they get partial value from V1, but event-time features are explicitly out of scope.

### S3 — Visiting relatives / occasional caregivers (not targeted)
Grandparents or friends watching the kid for a day. Need extreme hand-holding (directions, parking, stroller notes). Nice acid test for clarity of activity descriptions, but no features built for them.

### S4 — Social coordinators (not targeted in V1)
Parents whose real goal is meeting other families. Their core need is RSVP/coordination — a different product. Discovery confirmed this wasn't the primary pain. Revisit only if usage shows friends forwarding activities to each other constantly.

## Implications of choosing S1
- Default sort: "what fits the next nap window," not "what's most popular."
- Every activity entry must carry: age fit, indoor/outdoor/water, cost, area of town, time needed, stroller-friendly.
- Weekly list stays short (8–10). S1 has no patience for browsing 40 options.
- Austin heat calendar is a first-class concern: summer lists skew splash pads, indoor play, library storytimes, early-morning parks.
