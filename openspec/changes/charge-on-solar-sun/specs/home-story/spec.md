# Spec Delta

## ADDED Requirements

### Requirement: Now says when the car charges on solar
When the car has Charge on Solar on, as the Distribution scene's car label decides it, the Now sentence's car clause SHALL say so: a car the label shows charging is "charging on solar at" its power, and a car the label shows as waiting for solar is "waiting for sufficient solar", then "at" its battery level when known. Any other car SHALL read as the Now sentence otherwise does.

#### Scenario: Charging on solar
- **WHEN** solar supplies all of the house's 1.1 kW, the Powerwalls are idle at 100%, and the car charges at 1.2 kW with Charge on Solar on
- **THEN** the sentence reads "Solar supplies the house. The Powerwalls are idle at 100%, and the car is charging on solar at 1.2 kW."

#### Scenario: Waiting for solar
- **WHEN** solar supplies all of the house's 1.1 kW, the Powerwalls are idle at 100%, and the car is `Stopped` at 0 kW and 80% with Charge on Solar on
- **THEN** the sentence reads "Solar supplies the house. The Powerwalls are idle at 100%, and the car is waiting for sufficient solar at 80%."

#### Scenario: Full with Charge on Solar on
- **WHEN** the car is `Complete` at 0 kW and 81% with Charge on Solar on
- **THEN** the car clause reads "and the car is at 81%"

#### Scenario: Charge on Solar off
- **WHEN** the car charges at 9.6 kW with `charge_on_solar` `userDisabled`
- **THEN** the car clause reads "and the car is charging at 9.6 kW"
