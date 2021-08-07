The Desktop Client currently includes the following reports:
* [Data Gaps](#data-gaps)
* [Leaf Wet Hours](#leaf-wet-hours)
* [Monthly Averages](#monthly-averages)
* [NOAA Month Summary](#noaa-month-summary)
* [NOAA Year Summary](#noaa-year-summary)
* [Rainfall](#rainfall)
* [Soil Temperature Hours](#soil-temperature-hours)
* [Station Records](#station-records)
* [Storm Rain](#storm-rain)
* [Sunrise & Sunset](#sunrise--sunset)
* [Sunshine Hours](#sunshine-hours)

Some reports require specific hardware.

Reports are built in a mix of SQL, JavaScript and Mustache templates. Customisation is possible as are adding entirely new reports - the Desktop Client Report Authoring manual covers how they're built in detail.

## Data Gaps
This report behaves differently depending on [[how the app is connected|Desktop-Client-Connection-Options]].

If connected using the Database backend, it displays all gaps in the stations historical record both marked (permanent) and unmarked along with how many samples are missing and a description for the gap if one is available:

![Unmarked Gaps](http://fremont.zx.net.nz/~david/github_images/unmarked-gaps.png)

If connected using the Web backend, it displays marked gaps only:

![Marked gaps via Web backend](http://fremont.zx.net.nz/~david/github_images/marked_gaps_b.png)

## Leaf Wet Hours
This report requires a Davis Wireless Vantage Pro2 weather station with the optional [Wireless Leaf & Soil Moisture/Temperature Station](https://www.davisinstruments.com/products/wireless-leaf-soil-moisture-temperature-station) (#6345) and at least one [Leaf Wetness Sensor](https://www.davisinstruments.com/products/leaf-wetness-sensor-vantage-pro-and-vantage-pro2) (#6420).

This report adds up the total number of hours leaf wetness met or exceeded a chosen threshold while a chosen temperature sensor fell within a particular range. The results are calculated for all enabled Leaf Wetness sensors. Output formatting is the same as WeatherLink. 

![Leaf Wet Hours Criteria](http://fremont.zx.net.nz/~david/github_images/leaf-wetness-criteria-50.png)
![Leaf Wet Hours](http://fremont.zx.net.nz/~david/github_images/leaf-wet-hours-50.png)

## Monthly Averages
This report shows average conditions for each of the twelve months over the stations entire dataset. Useful as a source of numbers for the NOAA Year Summary report if official figures are unavailable for your location.

![Monthly Averages Report](http://weather.zx.net.nz/s/sb/desktop/images/reports/monthly_averages_results.png)

## NOAA Month Summary
The standard NOAA Month Summary as provided with most personal weather station software. Degree days are always calculated using the integration method.

![NOAA Month Criteria Page](http://weather.zx.net.nz/s/sb/desktop/images/reports/noaa_month_criteria.png)
![NOAA Month Report](http://weather.zx.net.nz/s/sb/desktop/images/reports/noaa_month_results.png)

## NOAA Year Summary
The standard NOAA Year Summary as provided with most personal weather station software. 

![NOAA Year Criteria Page](http://weather.zx.net.nz/s/sb/desktop/images/reports/noaa_year_criteria.png)
![NOAA Year Report](http://weather.zx.net.nz/s/sb/desktop/images/reports/noaa_year_results.png)

## Rainfall
This report calculates rainfall totals by year, and month along with per-month highs, lows and averages across the stations entire data set.

![Rainfall report](http://weather.zx.net.nz/s/sb/desktop/images/reports/rainfall_results.png)

## Soil Temperature Hours
Soil temperature hours can be used to select a time to plant based on the portion of time that soil temperature is above freezing (or any other threshold).

While this report is available for all weather stations and temperature sensors it is best used with a Wireless Davis Vantage Pro2 equipped with a #6345 Leaf & Soil Transmitter and a #6470 Soil Temperature probe. 

![Soil Temperature Hours Criteria](http://fremont.zx.net.nz/~david/github_images/soil-temperature-hours-criteria-50.png)
![Soil Temperature Hours](http://fremont.zx.net.nz/~david/github_images/soil-temperature-hours-50.png)

## Station Records
This report shows records (highs and lows) over the weather stations entire data set along with the times those records were set.

![Station Records Report](http://weather.zx.net.nz/s/sb/desktop/images/reports/station_records_results.png)

## Storm Rain
This report implements an algorithm similar to (but not yet the same as - see bug [#26](https://github.com/davidrg/zxweather/issues/26)) the Vantage Pro2 for computing rain storms.

![Storm Rain Report](http://weather.zx.net.nz/s/sb/desktop/images/reports/storm_rain_results.png)
![Storm Chart](http://weather.zx.net.nz/s/sb/desktop/images/reports/storm_rain_plot.png)

## Sunrise & Sunset
This report computes sunrise and sunset times for a chosen timespan and location.

![Sunrise and Sunset Report Criteria Page](http://weather.zx.net.nz/s/sb/desktop/images/reports/sunrise_sunset_criteria.png)
![Sunrise and Sunset Output A](http://weather.zx.net.nz/s/sb/desktop/images/reports/sunrise_sunset_results_table.png)
![Sunrise and Sunset Output B](http://weather.zx.net.nz/s/sb/desktop/images/reports/sunrise_sunset_results_plain.png)
![Sunrise and Sunset Output C](http://weather.zx.net.nz/s/sb/desktop/images/reports/sunrise_sunset_results_table_hours_shift.png)

## Sunshine Hours
This report requires a Davis Vantage Pro2 equipped with a Solar Radiation sensor. It calculates hours of bright sunshine by comparing readings from the weather stations solar sensors to the calculated maximum solar radiation based on the stations location and the time of year. 

Note that the numbers produced by this report are not a true count of sunshine hours but rather an approximation. To calculate real sunshine hours a proper Sun Recorder is required. 

This report implements two algorithms for calculating maximum solar radiation. Each algorithm takes a parameter which you may wish to adjust for your location. Additionally the threshold altered to control how close the solar radiation sensors must be to the calculated maximum for it to be considered bright sunshine. The Raw Data output produced by this report may be useful in fine-tuning these parameters. 

![Sunshine Hours Criteria](http://fremont.zx.net.nz/~david/github_images/sunshine-hours-criteria-50.png)
![Sunshine Hours A](http://fremont.zx.net.nz/~david/github_images/sunshine-hours-a-50.png)
![Sunshine Hours B](http://fremont.zx.net.nz/~david/github_images/sunshine-hours-b-50.png)
![Sunshine Hours C](http://fremont.zx.net.nz/~david/github_images/sunshine-hours-c-50.png)