## Context

The Today chart (`components/home/today.tsx`) is a recharts `ComposedChart` over the day's 5 minute records, with the forecast's dashed `Line` given its own `data` (one point per hour, at :30). In recharts 3, once any series carries its own data, the axis measures the series that aren't stacked against that data alone (`combineDisplayedData` in `recharts/lib/state/selectors/axisSelectors.js`). The solar `Area` has no `stackId`, so its values are looked up in the forecast's rows, found missing and left out. The stacked flows below zero are measured on the chart's rows as their own stack group, which is why the bottom of the axis is right and only the top is wrong.

## Goals / Non-Goals

**Goals:**
- The kW axis's top reaches the day's highest solar, with round ticks from 0.

**Non-Goals:**
- Reshaping the chart's data or its tooltip.
- Changing the other charts: none gives a series its own data.

## Decisions

- **Give the solar area its own data.** The solar `Area` gets `data={rows.records}`, the rows the chart already holds, so recharts finds solar's values among the series data it measures. The axis keeps its default domain, from 0 (lower when the flows go below it) to rounded ticks above the highest value drawn.
  - *A function domain on the `YAxis`* (the first plan, with its top at `Math.max(max, peak)`) drew solar in full, but recharts rounds ticks only when one end of the domain is `"auto"`: with both ends functions the ticks read 3.94, 2.99, 0.99 and -1.01 kW on the live chart, and with an `"auto"` bottom the axis started at the forecast's lowest hour rather than 0 on a day without flows below zero.
  - *Merge the forecast into the records* removes the cause, but the records stop at now while the forecast covers the day, so the rows would need padding to midnight and `TodayDetails` would need to tell the two apart again.
  - *Give solar its own `stackId`* fixes the axis only through how recharts groups stacks, which a reader can't see from the code.

## Risks / Trade-offs

- [A later recharts may measure every series again] -> solar's own data stays correct either way; the test checks the drawn axis, not recharts' internals.
- [The tooltip reads series with their own data by position] -> checked on the live chart: hovering still shows solar, the Powerwalls and PG&E for the moment under the pointer.
- [A rare spike sets the top] -> intended: the spec asks for everything drawn to fit.

## Rollout

Released as v2026.11.29.0 on 2026-11-29; its Deploy run passed in 3m39s. On the live site that afternoon, with Playwright at 1440 x 900 and 390 x 844, the Today chart's kW axis read -2 to 6 kW with solar's morning peak near 4 kW drawn in full above the forecast's dashed line, and hovering still showed solar, the Powerwalls and PG&E.
