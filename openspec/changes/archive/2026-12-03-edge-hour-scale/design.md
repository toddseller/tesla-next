# Design

## Context

`lib/forecast.ts` builds one scale per hour of the day from `hourScale` (each hour's summed Wh and W/m² over the 30 days before the day), and `perWm2` turns it into a map of Wh per W/m², 0 where an hour had no sunlight. The forecast card, the days ahead and `expectedHours` (the Solar page's day views) all read that map. See proposal.md for why the edge hours break.

Production on 2026-12-03, the 30 days before today:

```
hour   W/m2 (30 d)   Wh per W/m2
 6         5            27.2    <- thin
 7     1,983             5.97
11    11,002            11.10
15     4,260             8.44
16        23           364.5    <- thin
all   72,632            ~10
```

## Goals / Non-Goals

**Goals:**
- Fix both daylight edges in the one place every caller shares.

**Non-Goals:**
- Changing how the hours shown are chosen, the 0.05 kWh noise floor, the daily (MJ/m²) scale for days without hours, or anything anton stores.

## Decisions

- **Whole-day scale as the fallback.** The sum of every hour's Wh over the sum of every hour's W/m², from the rows `hourScale` already returns, so no new query. Alternatives: a fixed cap on the scale (arbitrary, and edge hours would still run high), or the nearest hour with enough sunlight (more code, and 3 PM's 8.4 is close to the day's ~10 anyway).
- **Thin means under 1% of the day's 30-day sunlight.** The cutoff is relative, so it scales with the season. On today's figures it catches 6 AM (5) and 4 PM (23) and keeps 7 AM (1,983, 2.7%) and 3 PM (4,260). A summer 6 AM can fall under it too; it then gets about 10 Wh per W/m² instead of maybe 5, on an hour expecting a few tenths of a kWh, so the error stays small.
- **An hour with no sunlight in its 30 days counts as thin.** It falls back like any thin hour, so an hour the season has just opened up no longer expects 0 kWh when the forecast puts sunlight in it. An hour whose own forecast is 0 W/m² still expects 0.
- **The change lives in `perWm2`.** That's the one shared map, and an hour missing from it already falls back (`?? 0`), so the default becomes the whole-day scale.

## Risks / Trade-offs

- [Past days' expected kWh on the Solar page shift slightly near sunrise and sunset] → Intended. They were inflated by the same flaw.
- [The 1% cutoff is a judgment] → It sits in one constant with a one-line why. The spec scenarios pin 6 AM, 7 AM and 4 PM on real figures.

## Rollout

Released as v2026.12.03.0 on 2026-12-03; its Deploy run passed. On the live site that morning, after a newer forecast had been fetched, today expected 8.3 kWh with its 4 to 5 PM hour at 0.4 kWh, and the next three days expected 21.8, 29.3 and 28.2 kWh, their sunset hours at 0.41, 0.24 and 0.30 kWh; every other hour matched the branch check against production.
