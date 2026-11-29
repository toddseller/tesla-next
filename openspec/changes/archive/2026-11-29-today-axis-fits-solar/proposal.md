## Why

The home page's Today chart cuts solar off flat when the day runs ahead of the forecast. Its kW axis stops just above the forecast's highest hour, so on 2026-11-29 morning solar near 1 kW was clipped at 0.8 kW, on desktop and phone alike. The chart reads as if solar hit a ceiling when it is the day's best news.

## What Changes

- The Today chart's kW axis reaches the highest solar drawn as well as the forecast's line and the flows below zero, so nothing it draws is cut off.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

- `home-story`: the Today's chart requirement says its kW axis holds every value it draws, with a scenario for solar above the forecast's peak.

## Impact

- `components/home/today.tsx`: the chart's kW axis.
- `components/home/today.test.tsx`: a test for the axis.
- No API, data or dependency change.
