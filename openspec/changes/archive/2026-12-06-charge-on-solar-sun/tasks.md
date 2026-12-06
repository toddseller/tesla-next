# Tasks

## 1. The rule (lib/scene/live-scene.ts)

- [x] 1.1 Add `charge_on_solar` to `Vehicle` and a `chargeOnSolar(vehicle)` helper returning "charging", "waiting", "on" or null as design.md decides; verify tests in `lib/scene/live-scene.test.ts`, written first and seen failing: each on state with active power is "charging", `Stopped` at 0 kW is "waiting", `Complete` is "on", `waitingForServer` with 1.2 kW is "charging", and `userDisabled`, `chargingOnAnything`, an unknown state, null and a missing field are null

## 2. The car label (live-flow-scene)

- [x] 2.1 Have `carLabel` carry the sun ("charging" or "idle", or none) and put "Waiting for sufficient solar" in the note in place of the age; verify tests in `components/scene/live-scene.test.tsx`, written first and seen failing, for each scenario in the `live-flow-scene` delta: yellow sun while charging, gray sun at 0 kW, no sun when off or null, the waiting note replacing "8 h ago", no waiting note for `Complete` or for `Stopped` with it off, and no sun in replay
- [x] 2.2 Draw the sun after the name in the label (`components/scene/live-scene.tsx`), lucide `Sun` with `role="img"` and `aria-label="Charge on Solar"`, colored by `scene.css` classes using `FLOW_COLORS.solar`'s yellow and the labels' gray; verify the test reads the sun by its accessible name and its class
- [x] 2.3 Check the rendered scene under `yarn build && yarn start` at 375 and 1440 pixels with a waiting car and a charging car (a stubbed live status): the sun sits beside the name, the note doesn't overlap a neighbor, and no CSP errors show in the console; if the note overlaps at 375, shorten the label's note per design.md and update the delta

## 3. The Now sentence (home-story)

- [x] 3.1 Have `nowSentence`'s car clause use `chargeOnSolar`: "charging on solar at" its power, "waiting for sufficient solar" then "at" its level when known, else as today; verify tests in `lib/home/now-sentence.test.ts`, written first and seen failing, for each scenario in the `home-story` delta, and run the full suite

## Workflow follow-up

- Run the `ponytail-review` in a clean session before the first commit; commit the code, then archive with the specs synced as `Archive charge-on-solar-sun`, one PR.
- Before pushing, a manual UI check on a running server (URL, not screenshots).
- After the tag release, with R2D2 plugged in on Charge on Solar, confirm teslasolar.report's Distribution and Home show the sun and, when it stops for lack of surplus, the waiting words.
