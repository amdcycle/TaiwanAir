# EDA pseudocode

```text
INPUT: Taiwan MOENV hourly AQI CSV
1. Read all rows and inspect the schema.
2. Parse observation timestamps and numeric AQI values.
3. Exclude rows with missing timestamps/counties/station IDs, invalid AQI outside 0–500, and duplicate station-hour records.
4. Aggregate station readings to county-hour means.
5. Compute each county's median hourly mean and maximum hourly mean.
6. Compute the nationwide mean AQI for each hour and mean AQI by local clock hour.
7. Plot the ten highest county medians, the nationwide hourly series, and the hour-of-day profile.
8. Report the observed date range, sample size, and limitations; do not infer causation.
```
