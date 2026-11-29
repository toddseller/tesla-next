## MODIFIED Requirements

### Requirement: Today's chart
The Today chapter SHALL chart the site day: solar made filled up to now, the forecast's expected kWh by hour as a dashed line across the whole day with the hours to come dimmed and captioned "still to come", and the Powerwalls charging and the grid exporting drawn below zero up to now. Its time axis SHALL be marked 12 AM at both ends, and 6 AM, 12 PM and 6 PM between. Its kW axis SHALL reach every value it draws, so no solar, forecast or flow below zero is cut off. A day without an hourly forecast SHALL draw solar and the flows below zero alone.

#### Scenario: Mid-afternoon
- **WHEN** a visitor opens `/` at 3:39 PM with today's hourly forecast stored
- **THEN** the chart fills solar to 3:39 PM, dashes the forecast from sunrise to sunset, dims the hours after 3:39 PM with "still to come" in them and shows the charging and export below zero, on an axis marked 12 AM, 6 AM, 12 PM, 6 PM and 12 AM

#### Scenario: Solar above the forecast's peak
- **WHEN** today has made 6 kW at 10 AM and the forecast's highest hour expects 3.6 kWh
- **THEN** the chart's kW axis reaches at least 6 kW, so the 10 AM solar is drawn in full above the dashed line
