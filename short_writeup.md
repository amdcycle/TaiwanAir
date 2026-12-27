# Breathing Across Taiwan: A Week of Air Quality

## Research question

How did reported air quality vary across Taiwan's counties and cities during a recent week? In particular, which places had the highest typical hourly Air Quality Index (AQI), and at what time was the Taiwan-wide station average highest?

AQI is an index used to communicate air quality; it is not itself a direct measurement of the mass of one pollutant. Comparing the index across places and times provides a useful starting point for exploring the monitoring data, while still requiring care about coverage and interpretation.

## Data source and scope

This analysis uses the hourly historical AQI dataset published by Taiwan's Ministry of Environment (MOENV). The source records the monitoring station, county or city, observation time, AQI, and—in some records—the pollutant identified as the main contributor to the AQI. The dataset also contains other pollutant readings and station details.

The bundled snapshot was retrieved on 26 December 2026. It contains 14,000 records covering 17 December 2026 at 14:00 through 24 December 2026 at 14:00. The data represents 84 monitoring stations across 22 Taiwanese counties and cities. This makes the project Taiwan-specific, but the short observation window means the analysis describes only this particular week.

## Cleaning and analysis

We parsed observation times into timestamps and converted AQI values to numbers so records could be sorted, grouped, and summarized. The data contained one AQI value of -1, which is outside the valid 0–500 range and was treated as an invalid sentinel rather than a real reading. Removing it left 13,999 usable station-hour records. No timestamps or numeric AQI values failed parsing, and no duplicate station-and-hour records were found.

To compare counties fairly, We first calculated the mean AQI across reporting stations within each county for each hour. We then calculated the median of those county-hour means over the sample period. This method prevents counties with more stations from automatically contributing more county-level observations to the comparison. It does not make the measure population-weighted: it describes monitored stations, not the average exposure of residents.

For the nationwide time series, We calculated the mean AQI across stations reporting in each hour. We also summarized readings by local clock hour to look for a possible within-day pattern. Finally, We examined the available dominant-pollutant labels, while keeping missing labels visible as a limitation.

## Findings

Kaohsiung City had the highest median county-hour mean AQI in the sample, at 62.9. The next-highest medians were Chiayi City at 60.0, Tainan City at 58.2, Pingtung County at 56.2, and Yunlin County at 48.5. These figures compare the typical county-hour station averages during this week; they should not be interpreted as a ranking of annual air quality.

The highest Taiwan-wide hourly mean in the sample was 60.1, recorded at 09:00 on 22 December 2026. The hourly time-series chart shows how the nationwide station average changed during the week, while its three-hour rolling mean smooths some short-term fluctuations. The county chart highlights the ten highest county medians, and the hour-of-day chart offers a separate view of average readings by local clock hour. Together, the charts describe patterns in the selected observations, rather than explaining why those patterns occurred.

Fine particulate matter (PM2.5) was the most frequently named dominant pollutant, appearing in 29.7% of all records. However, 61.9% of the records had no pollutant label. The pollutant comparison is therefore incomplete and should not be treated as a complete accounting of what drove AQI readings.

## Limitations and next steps

This is a one-week snapshot, so it cannot establish seasonal patterns, long-term improvement or decline, or what conditions are typical across a full year. Station coverage varies by place and time, and some hours may have fewer reporting stations than others. The county summaries are not adjusted for population, and the AQI and pollutant fields do not establish the cause of a reading. Missing dominant-pollutant labels further limit pollutant comparisons.

A stronger follow-up would analyze a longer period, report station coverage alongside each county and hour, and compare results across seasons or years. It could also examine pollutant measurements separately, with care to distinguish concentration units from the AQI scale.

## Sources

- [MOENV historical air quality index dataset](https://data.moenv.gov.tw/en/dataset/detail/AQX_P_488)
- [Taiwan Government Open Data dataset 151824](https://data.gov.tw/dataset/151824)
- [Taiwan Open Government Data License](https://data.gov.tw/license)