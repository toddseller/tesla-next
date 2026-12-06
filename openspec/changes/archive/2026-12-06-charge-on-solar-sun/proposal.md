# Proposal

## Why

R2D2 is set to Charge on Solar, so when it's plugged in and not charging, it's usually waiting for enough surplus solar rather than full or stopped. The site can't tell those apart today. anton-tesla-api-ws now sends the plugged-in car's Charge on Solar state with the live status (`vehicle.charge_on_solar`), so the site can show it.

## What Changes

- The Distribution scene's car label shows a sun beside the car's name while the car's Charge on Solar is on: solar yellow while the car charges, gray while it doesn't.
- While Charge on Solar is on and the car is plugged in but stopped, with no power flowing, the label's note line reads "Waiting for sufficient solar".
- The Home page's Now sentence says the same in words: "the car is charging on solar at 1.2 kW" while the sun is yellow, "the car is waiting for sufficient solar at 80%" while waiting.
- Charge on Solar counts as on for `chargingOnExcessSolar`, `noChargeRecommended` and `waitingForServer`; every other state, and none, shows no sun. The timing (charging or not) comes from the live status's own charging power and state, which follow the car within seconds, not from the Charge on Solar state, which trails it by a minute or two.

Out of scope: replay (its intervals carry no Charge on Solar state, so replay shows no sun), history of when Charge on Solar was on, and a state's age.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

- `live-flow-scene`: the car label gains the Charge on Solar sun and the waiting note.
- `home-story`: the Now sentence's car clause says when the car charges on solar or waits for it.

## Impact

- Code: `lib/scene/live-scene.ts` (the `Vehicle` type and the car label's parts), `components/scene/live-scene.tsx` and `components/scene/scene.css` (the sun in the label), `lib/home/now-sentence.ts`, and their tests.
- Data: reads `vehicle.charge_on_solar` from the live status, which `/api/live` already forwards unchanged; no database or API change.
- Depends on anton-tesla-api-ws's `charge-on-solar-in-live-status`, deployed 2026-12-06.
