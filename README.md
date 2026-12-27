# Weather_pipeline

Fetching daily weather forecasts for London, Leeds and Bristol from the Open-Meteo API.

## How it works

- Saves the raw API response for each city as JSON
- Calculates average maximum temperature (°C) and total rainfall (mm)

## Run it
Install `requests`, then run `Fetch_Weather.ipynb`.

## Next
Load all cities into a database and add data quality checks.
