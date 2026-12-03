# Tasks

## 1. Whole-day scale for thin hours

- [x] 1.1 In `lib/forecast.test.ts`, add a test for the hour of sunset and the hour of sunrise: a scale where 4 PM and 6 AM have under 1% of the day's sunlight with a large own ratio, and 7 AM just over 1% with its own ratio; 4 PM and 6 AM expect sunlight times the whole-day scale, 7 AM keeps its own. Run it and see it fail on the 4 PM figure.
- [x] 1.2 Change "an hour of the day without a scale expects nothing" to expect its sunlight times the whole-day scale, and add that an hour forecasting 0 W/m² expects 0. Run it and see it fail.
- [x] 1.3 In `lib/forecast.db.test.ts`, change the April test so April 16's 11 AM, with no scale of its own, expects 300 W/m² times the whole-day 8 Wh per W/m², 2.4 kWh. Run it and see it fail.
- [x] 1.4 Change `perWm2` in `lib/forecast.ts` so an hour under 1% of the day's 30-day sunlight, or missing, takes the whole-day scale. Verify with `yarn test` (the whole suite passes).

## 2. Check against production

- [x] 2.1 Run the branch in a throwaway container on onyx against production and check that today's Today by hour has no bar at the sunset hour above the midday bars, and that today's tile and the days ahead expect totals in line with recent days. Remove the container afterwards.

## Workflow follow-up

- Review the uncommitted diff with `ponytail:ponytail-review` in a fresh subagent and fix the chosen findings test-first.
- Commit the code, then archive the change (spec sync included) as a second commit, `Archive edge-hour-scale`, before opening the PR.
