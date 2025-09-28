# Week_5_Assignment
NYC Flights 2013 — Extremes & Wind (pandas)

This project answers three questions using Python + pandas and the CSVs from the nycflights13 dataset:

What is the northernmost airport in the United States?

What is the easternmost airport in the United States?

On 2013-02-12, which New York–area airport (EWR/JFK/LGA) had the windiest weather?

The notebook computes candidates from data, documents assumptions, and includes brief web-based validation notes for the final answers.

Data sources

Per the assignment, the source data are the raw CSVs in hadley/nycflights13:

airports.csv
https://raw.githubusercontent.com/hadley/nycflights13/master/data-raw/airports.csv

weather.csv
https://raw.githubusercontent.com/hadley/nycflights13/master/data-raw/weather.csv

Methods & assumptions (summarized)
1) Northernmost airport (U.S.)

Use airports.csv columns: faa, name, lat, lon, tzone.

U.S. filter: the file doesn’t include a country column, so we keep airports whose tzone starts with "America/" and have a 3-letter faa code. This keeps the 50 states and U.S. territories.
Note: You can tighten/relax this filter and note it in “Assumptions.”

Sort by lat (descending) and inspect the top few; report #1 and list the top 5 for context.

2) Easternmost airport (U.S.)

Ambiguity: “easternmost” can mean two different things:

By longitude across both hemispheres: pick the maximum lon in the usual −180…+180 scale. Because parts of Alaska cross the 180th meridian, an Aleutian airport (in the Eastern Hemisphere) can be the “easternmost” by longitude.

Restricted to the Western Hemisphere only (lon < 0): the airport with longitude closest to 0°W (least negative), typically in the U.S. Virgin Islands.

The notebook computes both answers and explains the difference in Markdown.

3) Windiest NYC airport on 2013-02-12

Filter weather.csv to year=2013, month=2, day=12 and origin ∈ {EWR, JFK, LGA}.

Use wind_speed (mph) and wind_gust (mph).

Outliers: drop physically impossible values (e.g., <0 or >150 mph) to avoid known dataset glitches.

For each airport, compute:

max_wind_speed, max_wind_gust, p95_wind_speed, and count of observations.

The “windiest” is the airport with highest max_wind_speed; if tied, use max_wind_gust.


