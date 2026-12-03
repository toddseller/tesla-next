# Proposal

## Why

Around sunset the Today by hour chart shows one huge bar, and the day's expected kWh grows with it. On 2026-12-03 the 4 to 5 PM hour expected about 14.6 kWh, more than the rest of the day combined, and today's tile expected about 24 kWh where about 9 was likely. Each hour of the day takes its scale from its own last 30 days. At the edges of daylight the panels kept making a little power while the forecast put almost no sunlight in that hour (23 W/m² over 30 days against 8.4 kWh made). That gives 4 PM 364.5 Wh per W/m² where midday runs 8 to 11, so any sunlight the forecast puts in that hour gets multiplied about 36 times. The morning edge has the same flaw (6 AM: 27 Wh per W/m² on 5 W/m²). The flaw appears whenever sunrise or sunset falls inside an hour.

## What Changes

- An hour of the day whose forecast sunlight over its 30 days is under 1% of the forecast sunlight over every hour of those days takes the whole day's scale instead of its own: the made kWh of every hour over the forecast sunlight of every hour, across the same 30 days. This covers the morning and evening edges alike.
- An hour of the day with no forecast sunlight in its 30 days now also takes the whole day's scale, rather than expecting 0 kWh. It still expects 0 kWh when its own forecast has no sunlight.
- The Solar page's day views pick this up too, because they use the same expected hours for past days.

## Capabilities

### New Capabilities

### Modified Capabilities
- `solar-forecast`: "An hour's expected kWh" gains the whole-day fallback for thin hours of the day and drops "no forecast sunlight in those days expects 0 kWh".

## Impact

- `lib/forecast.ts`: the per-hour scale map (`perWm2`) is shared by the forecast card, the days ahead and `expectedHours`, so one change reaches all three.
- `lib/forecast.test.ts`, `lib/forecast.db.test.ts`: the two tests that pin "no scale expects 0" change, and a test for a thin edge hour is added.
- No API shape, database or anton change. anton stores each hour's sunlight under the hour it covers, so its data is not at fault.
