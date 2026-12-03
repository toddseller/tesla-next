## MODIFIED Requirements

### Requirement: An hour's expected kWh
An hour's expected kWh SHALL be its forecast sunlight times its hour of the day's scale: the kWh that hour of the day made over the 30 days before the hour's own day, divided by its forecast sunlight over the same days, counting only hours with both. An hour of the next three days SHALL take its scale from the 30 days before today instead. An hour of the day whose forecast sunlight over those days is under 1% of the forecast sunlight of every hour of those days SHALL take the whole day's scale instead: every hour's kWh made over every hour's forecast sunlight, across the same days.

#### Scenario: Scaling 10 AM
- **WHEN** the 10 to 11 AM hours of the last 30 days made 128 kWh under 15,300 W/m² of forecast sunlight, and today's 10 AM forecasts 532 W/m²
- **THEN** 10 AM today expects about 4.5 kWh

#### Scenario: A past day's hour
- **WHEN** the 11 AM to noon hours of March 17 to April 15, 2026 give a scale, and April 16's 11 AM forecasts its sunlight
- **THEN** April 16's 11 AM expects that sunlight times the scale of the 30 days before April 16, not of the 30 days before today

#### Scenario: A day ahead's hour
- **WHEN** it is November 10 and Thursday, November 12's 10 AM forecasts 330 W/m²
- **THEN** it expects 330 W/m² times 10 AM's scale from October 11 to November 9, the same scale as today's 10 AM

#### Scenario: The hour of sunset
- **WHEN** the 4 to 5 PM hours of the last 30 days made 8.4 kWh under 23 W/m² of forecast sunlight, every hour of those days had 72,600 W/m² and made 730 kWh, and today's 4 PM forecasts 40 W/m²
- **THEN** 4 PM today expects about 0.4 kWh, at the whole day's scale, not about 14.6 kWh at its own

#### Scenario: The hour of sunrise
- **WHEN** the 6 to 7 AM hours of the last 30 days made 0.14 kWh under 5 W/m² of forecast sunlight, every hour of those days had 72,600 W/m² and made 730 kWh, and today's 6 AM forecasts 10 W/m²
- **THEN** 6 AM today expects about 0.1 kWh, at the whole day's scale

#### Scenario: An hour with enough sunlight keeps its own scale
- **WHEN** the 7 to 8 AM hours of the last 30 days had 1,983 W/m² of forecast sunlight, every hour of those days had 72,600 W/m², and 7 AM made 5.97 Wh per W/m²
- **THEN** 7 AM keeps its own 5.97 Wh per W/m², since 1,983 is over 1% of 72,600

#### Scenario: An hour of the day with no sunlight in its 30 days
- **WHEN** no 5 to 6 PM hour of the last 30 days had forecast sunlight, and today's 5 PM forecasts 20 W/m²
- **THEN** 5 PM today expects 20 W/m² times the whole day's scale

#### Scenario: No sunlight forecast for the hour
- **WHEN** today's 5 PM forecasts 0 W/m²
- **THEN** 5 PM today expects 0 kWh, whatever its scale
