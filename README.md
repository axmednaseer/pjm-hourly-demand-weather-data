# PJM hourly electricity demand + weather forecasts (July 2021 - November 2026)

A small, cleaned data file for a university machine-learning course project: forecasting the next day's hourly electricity demand of the PJM grid (USA).

**File:** `data/pjm_hourly_weather_2021-07_2026-11.csv` (47,496 rows, one per hour, 11 columns, about 4 MB)

## Columns

| Column | Meaning |
|---|---|
| `utc` | Timestamp in UTC, as given by EIA (time at the end of the hour) |
| `demand_filled` | PJM electricity demand in MW. 4 impossible values were replaced by a straight line between neighbouring hours; 167 hours that were empty were filled with the same hour one week earlier |
| `was_missing` | `True` for those 167 filled hours (do not score or train on them) |
| `operator_fc` | PJM's own day-ahead demand forecast (MW) as published in EIA-930. 169 hours are empty. Looks stamped about one hour early; this is not documented by EIA |
| `temp_fc` | Temperature forecast (deg C), made about 2 days earlier, average of 5 cities. Empty for 521 hours (archive gap Dec 2023 - Jan 2024, and the last hours of the file) |
| `temp_obs` | The weather model's later estimate of the real temperature (deg C), 5-city average |
| `temp_fc_Chicago`, `temp_fc_Newark`, `temp_fc_Philadelphia`, `temp_fc_Pittsburgh`, `temp_fc_Washington_DC` | The same temperature forecast for each city |

## Sources and credits

- **Demand and operator forecast:** U.S. Energy Information Administration, *Hourly Electric Grid Monitor (EIA-930)*, balancing authority PJM. Public US government data. https://www.eia.gov/electricity/gridmonitor/
- **Weather:** Weather data by [Open-Meteo.com](https://open-meteo.com/) (Previous Runs API, GFS model), licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).

The data are provided as is, for study purposes, without any warranty.
