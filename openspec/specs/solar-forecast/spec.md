# solar-forecast Specification

## Purpose

The Solar page's forecast: how much solar today and the next three days should bring, from the stored sunlight forecast scaled by what the panels have made lately, with an honest word on how far off it can be.

## Requirements

### Requirement: The forecast card
The Solar page's range view SHALL show a "Solar forecast" card below the range chart, served with the page, with a tile for today and one for each of the next three days, site time, and a footnote saying the figures are the forecast sunlight scaled by the panels' last 30 days, that bars run to a good day with its kWh, and that a forecast is usually within about 4 kWh, coastal fog being hardest to call. The card SHALL show only when the range includes today. A day's own view SHALL NOT show the card.

#### Scenario: Opening the Solar page
- **WHEN** a viewer opens `/solar` on November 10, 2026
- **THEN** the first response holds the Solar forecast card, with Today, Tomorrow, Thursday and Friday, below the range chart

#### Scenario: A past range
- **WHEN** a viewer opens `/solar?start=2023-04-01&end=2023-04-30` on November 10, 2026
- **THEN** the page shows April 2023's bars without the forecast card

#### Scenario: A range running past today
- **WHEN** a viewer opens the true-up year 2026-10-01 to 2027-09-30 on November 10, 2026
- **THEN** the page shows the forecast card below the chart

#### Scenario: A day's view
- **WHEN** a viewer opens `/solar?day=2026-11-09`
- **THEN** the page shows that day without the forecast card

### Requirement: Expected kWh
A day's expected kWh SHALL be the sum of its hours' expected kWh when the hourly forecast covers that day; otherwise its stored forecast sunlight times the scale (the solar kWh over the forecast sunlight across the last 30 days before today with both). Either way it SHALL be rounded to a tenth, the figure every page shows for that day. With fewer than 7 such days there SHALL be no expected kWh.

#### Scenario: Scaling by the last 30 days
- **WHEN** the last 30 days made 900 kWh under 360 MJ/m² of forecast sunlight, tomorrow's forecast is 13.2 MJ/m², and tomorrow has no hourly forecast
- **THEN** tomorrow's expected kWh is 33.0

#### Scenario: A day with its hours
- **WHEN** today's hourly forecast expects 17.95 kWh across its hours and its daily sunlight would scale to 17 kWh
- **THEN** today's expected kWh is 18.0, and the expected by now can never exceed it

#### Scenario: A sum that would round down
- **WHEN** today's hours sum to 18.43 kWh and by late afternoon 18.4 kWh was expected by now
- **THEN** today's expected kWh is 18.4, the same on the Solar forecast tile, the Solar day view and the home page

#### Scenario: Too little history
- **WHEN** only 5 of the last 30 days have both a solar total and a stored forecast
- **THEN** no day has an expected kWh and the card says there is no forecast right now

### Requirement: Today's tile
Today's tile SHALL show today's expected kWh to a tenth, today's solar so far in kWh to one decimal, a bar of the so-far against the expected (full at or past it), and today's sky, with today marked apart from the other days. Today's sky SHALL be the sky now when the latest stored weather reading is less than 3 hours old, and the forecast's otherwise. Without an expected kWh it SHALL show the kWh so far alone.

#### Scenario: Mid-morning
- **WHEN** today's expected kWh is 31.4 and 9.6 kWh has been made so far
- **THEN** today's tile reads 31.4 kWh expected and 9.6 kWh so far, with its bar about a third full

#### Scenario: A better day than forecast
- **WHEN** 34.2 kWh has been made against 31.4 expected
- **THEN** the bar is full and the tile reads 34.2 kWh so far

#### Scenario: Clear skies under a foggy forecast
- **WHEN** today's forecast code is 45 and the latest weather reading, 10 minutes old, is code 0 in daylight
- **THEN** today's tile reads Sunny now with the sun icon

#### Scenario: No recent reading
- **WHEN** the latest weather reading is 4 hours old
- **THEN** today's tile shows the forecast's sky, without "now"

### Requirement: The next three days
Each of the next three days SHALL show its name (Tomorrow, then the weekday), its date on wide screens, its expected kWh to a tenth, a bar of the expected kWh against the good day, and its sky as a label with an icon. The good day SHALL be the most solar made on any of the last 30 days before today, shown as a whole kWh, and a bar SHALL be full at or past it.

#### Scenario: Three days ahead
- **WHEN** the good day is 37 kWh and Thursday's expected kWh is 14.2
- **THEN** Thursday's tile reads 14.2 kWh, its bar about two fifths full, and the footnote names 37 kWh as the good day

#### Scenario: A good day stored with float noise
- **WHEN** the best of the last 30 days is stored as 43.29999923706055 kWh
- **THEN** the footnote reads "Bars run to a good day, 43 kWh"

### Requirement: The sky
A forecast day's sky SHALL follow its daylight weather code, the most severe weather between sunrise and sunset, or its daily code when it has none: 0 Sunny, 1 and 2 Partly cloudy, 3 Cloudy, 45 and 48 Fog likely, 51 to 67 and 80 to 82 Rain, 71 to 77, 85 and 86 Snow, 95 to 99 Thunderstorms, each with its own icon. A code outside these SHALL show Cloudy.

#### Scenario: Morning fog
- **WHEN** Thursday's daylight weather code is 45
- **THEN** Thursday reads Fog likely with the fog icon

#### Scenario: Fog only overnight
- **WHEN** Friday's daily code is 45 and its daylight code is 1
- **THEN** Friday reads Partly cloudy

#### Scenario: A day stored before the daylight code
- **WHEN** a day has a daily code of 3 and no daylight code
- **THEN** it reads Cloudy

### Requirement: Snow on a mild day
A forecast day's snow code SHALL read Rain, with the rain icon, when the day's forecast low is above freezing (0 °C). A day at or below freezing, or without a stored low, SHALL keep Snow.

#### Scenario: Snow on a mild day
- **WHEN** tomorrow's daylight code is 73 and its low is 8.9 °C
- **THEN** tomorrow reads Rain with the rain icon

#### Scenario: Snow on today's tile without a recent reading
- **WHEN** today's daylight code is 73, its low is 8.9 °C, and the latest reading is 4 hours old
- **THEN** today's tile reads Rain, without "now"

#### Scenario: Snow on a freezing day
- **WHEN** Friday's daylight code is 73 and its low is -1.5 °C
- **THEN** Friday reads Snow

#### Scenario: Snow on a day stored before the low was kept
- **WHEN** Friday's daylight code is 73 and it has no low
- **THEN** Friday reads Snow

### Requirement: The sky now
Today's sky now SHALL name the sky the Distribution scene draws from the latest reading, the airport's observed low cloud replacing the model's when present: under 25% cover Sunny now, under 75% Partly cloudy now, from 75% Cloudy now. A fog code SHALL read Fog now only at 100% cover; rain, snow and thunderstorm codes keep their groups with "now". Between sunset and sunrise Sunny SHALL read Clear, with moon icons.

#### Scenario: The model's few clouds under the airport's clear sky
- **WHEN** the latest reading, at 10 AM, has code 1 and 21% low cloud from the model, and the airport reports no low cloud
- **THEN** today's tile reads Sunny now with the sun icon, as the Distribution page draws a clear sky

#### Scenario: Scattered cloud at the airport
- **WHEN** the airport reports scattered low cloud, 44%, at midday
- **THEN** today's tile reads Partly cloudy now

#### Scenario: The marine layer
- **WHEN** the airport reports broken or overcast low cloud, 75% or more, at 9 AM
- **THEN** today's tile reads Cloudy now

#### Scenario: Fog now
- **WHEN** the latest reading, in daylight, is code 45 with no airport report
- **THEN** today's tile reads Fog now

#### Scenario: The model's fog under a clear airport
- **WHEN** the latest reading is code 45 and the airport reports no low cloud
- **THEN** today's tile reads Sunny now

#### Scenario: Rain now
- **WHEN** the latest reading is code 61
- **THEN** today's tile reads Rain now

#### Scenario: A clear night
- **WHEN** the latest reading at 9 PM has 5% cover
- **THEN** today's tile reads Clear now with the moon icon

### Requirement: An old forecast
When the card shows the days ahead and the newest stored forecast for today or the days ahead was fetched more than 6 hours ago, the card SHALL say "Forecast from" and that time beside its title. Otherwise the card SHALL show no time.

#### Scenario: The fetch has been failing
- **WHEN** it is 11:00 AM and the newest forecast was fetched at 4:15 AM
- **THEN** the card's title reads Solar forecast with "Forecast from 4:15 AM" beside it

#### Scenario: A fresh forecast
- **WHEN** the newest forecast was fetched 40 minutes ago
- **THEN** the card shows no time

### Requirement: No forecast right now
When no forecast for the days ahead was fetched in the last 24 hours, or there is no expected kWh, the card SHALL say "No forecast right now" in place of the three days and show no expected kWh for today, no forecast time and no footnote sentence about the bars, while today's tile still shows the kWh so far.

#### Scenario: anton hasn't fetched for a day
- **WHEN** the newest forecast was fetched 26 hours ago
- **THEN** the card reads No forecast right now with no "Forecast from" time, and today's tile shows only the kWh so far

### Requirement: The card stays current
The card SHALL reload when a totals event arrives for today and when the live stream reopens, keeping what it shows when a reload fails.

#### Scenario: More sun comes in
- **WHEN** the card shows 9.6 kWh so far and a totals event for today arrives
- **THEN** the card reloads and shows the new kWh so far, with no page reload

### Requirement: The card on a phone
On a 375-pixel-wide screen the card SHALL fit with no horizontal scrolling: today's tile full width, then each of the next three days as one row of name and sky, bar, and expected kWh, with the day's high and low under its expected kWh.

#### Scenario: On a phone
- **WHEN** the Solar page is 375 pixels wide
- **THEN** the card shows today's tile and three day rows with no horizontal scrolling

#### Scenario: A day row's temperatures
- **WHEN** the Solar page is 375 pixels wide and tomorrow's high and low are 64° and 52°
- **THEN** tomorrow's row reads 64° / 52° under its expected kWh

### Requirement: Forecast data
`GET /api/forecast` SHALL answer status 200 with `{"data": {...}}` holding the card's figures for today, as the page renders them.

#### Scenario: Reloading the card
- **WHEN** the page asks `/api/forecast` after a totals event
- **THEN** it gets today's kWh so far, expected kWh and temperature now, today's hours, the next three days' expected kWh, skies, highs and lows and hours, the good day, and the newest forecast's fetch time

### Requirement: Today by hour
With Today chosen, under the day tiles the card SHALL show "Today by hour", full width: one column per hour of today, site time, from the first to the last hour with forecast sunlight or at least 0.05 kWh made. Each column SHALL show a faded bar up to the hour's expected kWh and, in front of it, a solid bar of the kWh made in it so far, with a tick at the expected kWh where the made kWh is higher. A kWh axis and hour labels SHALL frame the columns, with a legend of "Generated" bars.

#### Scenario: A foggy morning
- **WHEN** 9 to 10 AM made 2.5 kWh against 4.3 expected
- **THEN** its solid bar reaches 2.5 kWh in front of a faded bar reaching 4.3, with no tick

#### Scenario: Beating the forecast
- **WHEN** 11 AM to noon made 5.9 kWh against 5.3 expected
- **THEN** its solid bar reaches 5.9 kWh with a tick at 5.3

#### Scenario: The hours ahead
- **WHEN** it is 1:40 PM and 2 to 3 PM expects 3.1 kWh
- **THEN** 2 PM shows only a faded bar reaching 3.1, and 1 PM a solid bar of its kWh so far in front of its faded bar

#### Scenario: On a phone
- **WHEN** the Solar page is 375 pixels wide
- **THEN** the panel shows every hour's column with no horizontal scrolling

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

### Requirement: Made against expected by now
Once today's first shown hour has started, the panel SHALL say how much today has generated by the end of the latest stored interval and how much was expected by then: the expected kWh of every hour already over, plus the share of the current hour gone by. After the last shown hour, once the sun has set, it SHALL compare the day's generated and expected kWh instead, as "N kWh generated today, against N expected".

#### Scenario: Early afternoon
- **WHEN** the latest interval ends at 1:40 PM, 23.9 kWh has been made, the hours to 1 PM expected 23.8 kWh and 1 to 2 PM expects 4.1
- **THEN** the panel reads 23.9 kWh generated by 1:40 PM, against 26.5 expected by now

#### Scenario: Before sunrise
- **WHEN** it is 6:15 AM and the first shown hour starts at 7
- **THEN** the panel shows the faded bars and no made-against-expected line

#### Scenario: Sun still up after the last forecast hour
- **WHEN** the last hour with forecast sunlight is 3 PM and the latest interval ends at 4:05 PM, before sunset
- **THEN** the panel still reads made by 4:05 PM, against expected by now

### Requirement: An hour's numbers
Pointing at an hour's column, or touching it, SHALL show the hour, like "9–10 AM", with its expected kWh, and its made kWh once the hour has started, each to one decimal.

#### Scenario: Touching 9 AM
- **WHEN** a viewer touches the 9 AM column after 10 AM
- **THEN** it shows 9–10 AM, made 2.5 kWh and expected 4.3 kWh

### Requirement: Without an hourly forecast
The card SHALL leave out Today by hour when no hour of today has a stored forecast, or when fewer than 7 of the 30 days before today have both forecast hours and intervals; the rest of the card SHALL show as before, with no tile a button. A day ahead with no stored forecast hour SHALL NOT be a button.

#### Scenario: A new install
- **WHEN** the forecast hours go back only 5 days
- **THEN** the card shows its tiles without Today by hour, and pressing a tile does nothing

#### Scenario: Friday not yet fetched by the hour
- **WHEN** Tomorrow and Thursday have forecast hours and Friday has none
- **THEN** Tomorrow and Thursday are buttons and Friday's tile is not

### Requirement: Choosing the day
When the card shows Today by hour, each of the next three days with forecast hours SHALL be a button that shows its hours in the chart under the tiles, and today's tile SHALL be one too while any day ahead is; Today is chosen when the page opens. The chosen day ahead SHALL be marked by a raised background; today's tile SHALL keep its outline and never change, so with Today chosen no tile is raised. A tile SHALL NOT change on hover.

#### Scenario: Choosing Thursday
- **WHEN** a viewer presses Thursday's tile
- **THEN** Thursday's tile is raised and pressed, and the chart shows Thursday's hours

#### Scenario: Back to Today
- **WHEN** Thursday is chosen and the viewer presses Today's tile
- **THEN** no tile is raised, Today's tile keeps its outline, and the chart shows Today by hour

#### Scenario: Opening the Solar page
- **WHEN** a viewer opens `/solar`
- **THEN** the chart shows Today by hour and no tile is raised

#### Scenario: No day ahead to choose
- **WHEN** the card shows Today by hour and "No forecast right now" in place of the days ahead
- **THEN** today's tile is not a button

#### Scenario: On a phone
- **WHEN** the Solar page is 375 pixels wide and the viewer taps Friday's row
- **THEN** Friday's row is raised and the chart shows Friday's hours, with no horizontal scrolling

### Requirement: A day ahead by hour
With a day ahead chosen, the chart SHALL be titled with its name as its tile names it, like "Tomorrow by hour" or "Thursday by hour", with its date beside the title, and SHALL show one faded bar per hour up to the hour's expected kWh, from the first to the last hour with forecast sunlight. It SHALL show no made kWh, no made-against-expected line and no ticks, and its legend SHALL name only Expected.

#### Scenario: Thursday's hours
- **WHEN** Thursday, November 12, is chosen and its 10 AM expects 2.8 kWh
- **THEN** the chart reads Thursday by hour with Thu, Nov 12 beside it, and 10 AM shows a faded bar reaching 2.8 kWh and no solid bar

#### Scenario: Touching an hour ahead
- **WHEN** a viewer touches Thursday's 10 AM column
- **THEN** it shows 10–11 AM with expected 2.8 kWh and no made kWh

### Requirement: The choice through a reload
When the card reloads, the chosen day SHALL stay chosen while it is still one of the next three days; otherwise the chart SHALL show Today.

#### Scenario: A totals event
- **WHEN** Thursday is chosen and a totals event for today reloads the card
- **THEN** Thursday stays chosen and its chart stays on screen

#### Scenario: Past midnight
- **WHEN** Tomorrow is chosen on a page left open past midnight and the card reloads
- **THEN** the chart shows Today by hour for the new day, and no tile is raised

### Requirement: Temperatures on the tiles
Today's tile SHALL show the latest weather reading's temperature in its lower right, across from the kWh so far, while that reading is less than 3 hours old. Each day ahead SHALL show its forecast high and low in its lower right, across from its sky, high first, like "64° / 52°". Temperatures SHALL be whole degrees in the viewer's temperature unit (display-units spec), with a bare "°". A tile without its temperature, or without both a high and a low, SHALL show none.

#### Scenario: A cool morning
- **WHEN** the latest reading, 10 minutes old, has 14.6 °C and the viewer's unit is °F
- **THEN** today's tile reads 58° in its lower right

#### Scenario: A cool morning in Celsius
- **WHEN** the latest reading, 10 minutes old, has 14.6 °C and the viewer's unit is °C
- **THEN** today's tile reads 15° in its lower right

#### Scenario: No recent reading
- **WHEN** the latest reading is 4 hours old
- **THEN** today's tile shows no temperature

#### Scenario: Tomorrow's high and low
- **WHEN** tomorrow's forecast has a high of 17.8 °C and a low of 11.1 °C and the viewer's unit is °F
- **THEN** tomorrow's tile reads 64° / 52° across from its sky

#### Scenario: Tomorrow's high and low in Celsius
- **WHEN** tomorrow's forecast has a high of 17.8 °C and a low of 11.1 °C and the viewer's unit is °C
- **THEN** tomorrow's tile reads 18° / 11° across from its sky

#### Scenario: A day stored before the high and low were kept
- **WHEN** Friday's forecast has no high or low
- **THEN** Friday's tile shows its sky alone
