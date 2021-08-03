zxweather includes a basic web interface which provides access to all data in the weather database. It supports WebSockets for updating graphs, current conditions and images automatically as fresh data is made available. At this stage the web interface is not easily themable - something that may be corrected in the future.

<!-- TODO: Pic -->

A live example of the web interface is available at http://weather.zx.net.nz/s/sb/. Note that the default station for this site doesn't have the most reliable internet (or power) and does tend to go offline from time-to-time. If there is no data you can try a different station with more reliable utilities: http://weather.zx.net.nz/s/hlz/

## Data Access

The Web Interface provides raw data in a number of formats (JSON, tab delimited) both to support its own interactive charts and to support the desktop client when its running over the internet. It also provides a few Cumulus-compatible data files for integration with 3rd-party software.