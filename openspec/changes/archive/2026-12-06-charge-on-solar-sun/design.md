# Design

## Context

The live status's `vehicle` reaches pages unchanged through `/api/live` and `use-site-data`, typed as `Vehicle` in `lib/scene/live-scene.ts`. `sceneState` turns it into the car label with `carLabel` (title, value, and a note that today holds only the battery level's age), and `components/home/now.tsx` passes it to `nowSentence`. Replay builds its own `Vehicle` from intervals, with a name and charging power only.

A test run on 2026-12-06 with R2D2 showed the `charge_on_solar` field (from anton's `charge-on-solar-in-live-status`) trailing the car by one to two minutes, while `charging_state` and `charging_power` follow it within about 10 seconds:

```
charging_state   kW    charge_on_solar
Complete         0     waitingForServer      plugged in at its limit
Starting         0
Charging         1.2   chargingOnExcessSolar charging on surplus
Stopped          0     noChargeRecommended   not enough surplus
Charging         9.6   userDisabled          turned off: full rate
Complete         0     waitingForServer      turned on again while full
```

## Goals / Non-Goals

**Goals:**
- One rule, in one place, for whether Charge on Solar is on, charging or waiting, used by both the label and the sentence.
- The sun never contradicts the flow drawn into the car.

**Non-Goals:**
- Aging out an old state, or telling "on" apart from a car the poller lost touch with.

## Decisions

**A `chargeOnSolar(vehicle)` helper in `lib/scene/live-scene.ts` returns `"charging"`, `"waiting"`, `"on"` or null.** On is the state being `chargingOnExcessSolar`, `noChargeRecommended` or `waitingForServer`; then charging is `active(charging_power)` (the 0.1 kW threshold the car's flow already uses), waiting is `charging_state === "Stopped"` with no active power, and anything else is plain on. `carLabel` and `nowSentence` both call it, so they can't disagree.
- `waitingForServer` counts as on: it appeared only after the setting was turned on, and steadily while the car sat full with it on.
- `chargingOnAnything` counts as off: unseen so far, and by its name the car charges from any source, so a sun there would claim solar it isn't using. Revisit if it shows up in the log.

**Timing from the car's own fields, the on/off from `charge_on_solar`.** Using the Charge on Solar state for charging or waiting would show "waiting" for up to two minutes after the car started drawing power, as the run did between 18:32 and 18:33. Using `charging_power` for color matches the flow line exactly; `Stopped` rather than "not charging" keeps a full (`Complete`) car from waiting forever.

**The waiting note takes the label's note line, in place of the battery level's age.** The label has room for one note at 375 pixels. A car waiting for solar is awake and plugged in, so its streamed level is rarely stale; when both apply, waiting is the more useful line.

**The sun is lucide's `Sun`, inline after the name, sized to the title's text.** The scene keeps its own styling (CLAUDE.md), so its colors are the scene's: `FLOW_COLORS.solar` for yellow, the labels' `#a3abb8` for gray, set from CSS classes in `scene.css`. It carries `role="img"` and `aria-label="Charge on Solar"`, with the waiting note as text, so a screen reader hears both. Its center is filled, which reads better at 11 pixels, and it carries the labels' three-layer dark halo as `drop-shadow` filters, since `text-shadow` doesn't reach an SVG and an outline alone got lost against a clear sky. Its classes are `scene-label-sun-*`: `scene-sun` is already the sky's sun layer.

**Replay needs nothing.** Its `Vehicle` has no `charge_on_solar`, so the helper returns null and no sun shows.

## Risks / Trade-offs

- [The waiting note could crowd the label at 375 pixels] → Checked in the rendered scene at 375 and 1440; if it overlaps a neighbor, shorten the label note to "Waiting for solar" and keep the full words in the Now sentence.
- [The state can be hours old if a car stayed out of Bluetooth range] → It is still the car's last word; the sun and the waiting note need the car plugged in, which the live status checks every 10 seconds.
- [A car that `Stopped` for another reason while Charge on Solar reads on] → The state would normally be `userStopped`, which is off; a lagging state could show "waiting" for up to two minutes.

## Migration Plan

Ships with a tag release as usual. The field is already in production's live status since anton's 2026-12-06 deploy; before it, the helper sees no field and shows nothing.
