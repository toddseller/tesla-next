# Tasks

## 1. The kW axis

- [x] 1.1 Test first (`components/home/today.test.tsx`): with a 10 AM record making 5.37 kW of solar and a forecast whose highest hour expects 3.6 kWh, the chart's top kW tick reads at least 5.37 kW and every tick is a round tenth. See it fail (the top tick stops at the forecast's 3.6), then give the solar `Area` in `components/home/today.tsx` the records as its own data, as design.md decides; the whole suite passes

## 2. Verify

- [x] 2.1 The whole suite passes, `yarn build` passes, and `openspec validate today-axis-fits-solar --strict` passes
- [x] 2.2 In an onyx branch container reading production, under `yarn build && yarn start`'s CSP: the Today chart at 1440 x 900 and 390 x 844 on a day solar ran above the forecast shows solar in full under the axis's top tick; give the URL for the manual check before any push
- [x] 2.3 `ponytail:ponytail-review` on the uncommitted diff in a fresh subagent before the first commit, with its findings reported to choose from; chosen fixes go test first

## Workflow follow-up

- The `santa-flyover` rollout record (`Record the santa-flyover rollout`) rides on this branch; mention it in the PR.
- Commit the code, then archive the change (syncing the `home-story` delta) as `Archive today-axis-fits-solar`, then open the PR; release only when asked.
