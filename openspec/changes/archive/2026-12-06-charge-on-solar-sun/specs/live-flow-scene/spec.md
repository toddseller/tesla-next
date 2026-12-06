# Spec Delta

## ADDED Requirements

### Requirement: The car label shows when Charge on Solar is on
While the live status's car has Charge on Solar on (`charge_on_solar` is `chargingOnExcessSolar`, `noChargeRecommended` or `waitingForServer`), its label SHALL show a sun beside the car's name, in the solar flow's yellow while the car charges at 0.1 kW or more, as its flow is drawn, and in the labels' gray otherwise. Any other state, or none, SHALL show no sun. The sun SHALL be named "Charge on Solar" for assistive technology.

#### Scenario: Charging on solar
- **WHEN** the live status's car is R2D2 charging at 1.2 kW with `charge_on_solar` `chargingOnExcessSolar`
- **THEN** the car label shows a yellow sun beside "R2D2"

#### Scenario: On but not charging
- **WHEN** the car charges at 0 kW with `charge_on_solar` `noChargeRecommended`
- **THEN** the car label shows a gray sun

#### Scenario: Charging before the state catches up
- **WHEN** the car charges at 1.2 kW and `charge_on_solar` is still `waitingForServer`
- **THEN** the sun is yellow

#### Scenario: Off
- **WHEN** the car's `charge_on_solar` is `userDisabled`, `chargingOnAnything`, another state, or null
- **THEN** the car label shows no sun

#### Scenario: Replay
- **WHEN** the scene replays a day
- **THEN** the car label shows no sun

### Requirement: The car label says when the car waits for solar
While the car has Charge on Solar on, its charging state is `Stopped` and it charges at under 0.1 kW, its label's note line SHALL read "Waiting for sufficient solar", in place of the battery level's age. A car that is `Complete` SHALL NOT be shown as waiting.

#### Scenario: Waiting
- **WHEN** the car is `Stopped` at 0 kW, 80%, with `charge_on_solar` `noChargeRecommended`
- **THEN** the car label reads "R2D2", "0 kW · 80%" and "Waiting for sufficient solar"

#### Scenario: Full
- **WHEN** the car is `Complete` at 0 kW with `charge_on_solar` `waitingForServer`
- **THEN** the label shows a gray sun and no waiting note

#### Scenario: Waiting with an old battery level
- **WHEN** the car is waiting for solar and its battery level was reported 8 hours ago
- **THEN** the note reads "Waiting for sufficient solar", not "8 h ago"

#### Scenario: Stopped with Charge on Solar off
- **WHEN** the car is `Stopped` at 0 kW with `charge_on_solar` `userDisabled`
- **THEN** the label has no waiting note
