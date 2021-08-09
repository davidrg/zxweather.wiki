This page documents the command line options accepted by the zxweather Desktop Client.

```
Usage: zxweather [options] url
zxweather desktop client

Options:
-?, -h, --help                     Displays this help
-v, --version                      Displays version information
-s, --station-code <station_code>  Override configured station code
-c, --config-file <config_file>    Configuration file
--report-path-add <path>           Add a directory to the report search path.
--report-path-remove <path>        Remove a directory from the report search path
--log-file <logfile>               Write log messages to the specified file
--show-config-wizard               Show the first-run configuration wizard on startup

Arguments:
url                                Open internal URL
```

If an instance of the application is already running for the configured (or specified) station code, the URL as well as report search path modifications will be passed on to the running instance. This allows you to add or remove report locations while the application is running or to instruct the application to, eg, plot a chart from a console.

## URLs
The URL parameter can be used to:
* Plot a chart
* Display the view-data window
* Display the view-images window

These are primarily intended for including in report HTML outputs (for example, the storm rain report has a link to plot a chart for each storm). They're documented in full in the _zxweather Desktop Client - Report Authoring_ manual.

### Plot a Chart or View Data

The URL to plot a chart is `zxw://plot`, and to view data it is `zxw://view-data`. The query string parameters are the same for both:

| Parameter     | Example Value            | Description                                                        |
| ------------- | ------------------------ | ------------------------------------------------------------------ |
| start         | 2017-07-24T00:00:00      | Start time                                                         |
| end           | 2017-07-24T23:59:59      | End time                                                           |
| title         | Temperature and Humidity | Optional: Title for the chart. Ignored for the view-images window. |
| graphs        | temperature+humidity     | List of graphs or columns to include.                              |
| columns       | temperature+humidity     | Same as "graphs" - use one or the other.                           |
| aggregate     | average                  | Optional: Aggregate function to use (if any)                       |
| grouping      | custom                   | Optional: Grouping size                                            |
| group_minutes | 25                       | Optional: Custom grouping minutes                                  |

#### Examples

* Plot a chart of a rain storm using the running total aggregate and no grouping: <br>
  `zxw://plot?start=2021-08-05 04:50:00&end=2021-08-08 22:05:00&title=Storm Starting 2021-08-05 04:50:00&graphs=rainfall&aggregate=running_total&grouping=custom&group_minutes=5`
* Plot a chart of solar radiation for a date:<br>
  `zxw://plot?start=2021-08-08T12:00:00.000Z&end=2021-08-09T11:59:59.999Z&title=Solar Radiation&graphs=solar_radiation`
* Show images for a particular date:<br>
  `zxw://view-images?date=2021-08-09`

#### Graph/column names:

If multiple graphs or columns are desired, separate them with the `+` symbol. For example: `temperature+humidity+rainfall`

* time
* temperature
* indoor_temperature
* apparent_temperature
* wind_chill
* dew_point
* humidity
* indoor_humidity
* pressure
* rainfall
* average_wind_speed
* gust_wind_speed
* wind_direction
* solar_radiation
* uv_index
* reception
* high_temperature
* low_temperature
* high_rain_rate
* gust_wind_speed
* evapotranspiration
* high_solar_radiation
* high_uv_index
* leaf_wetness_1
* leaf_wetness_2
* leaf_tempreature_1
* leaf_temperature_2
* soil_moisture_1
* soil_moisture_2
* soil_moisture_3
* soil_moisture_4
* soil_temperature_1
* soil_temperature_2
* soil_temperature_3
* soil_temperature_4
* extra_humidity_1
* extra_humidity_2
* extra_temperature_1
* extra_temperature_2
* extra_temperature_3

#### Aggregate functions:

* none
* average
* min
* max
* sum
* running_total

#### Groupings

* none
* hour
* day
* month
* year
* custom

Custom groupings require the `group_minutes` parameter to be supplied with the number of minutes to group by.

### Display the View Images window

To display the view-images window for a particular date, use `zxw://view-images?date=2021-09-08` where the date is in the format YYYY-MM-DD