This page describes the zxweather authors personal weather station setup. This zxweather setup is spread over three locations in two countries and serves as an example of the sort of complex deployments zxweather can support.

The author mostly uses the [[Desktop client]] connecting to the Web UI in Fremont even though, at home at least, he could connect directly to the database.

### Port Charles, Coromandel Peninsula, New Zealand
A wired Vantage Pro2 Plus in a remote location with unreliable power and unreliable expensive internet. It uses an old Ubiquiti AirCam for hourly photos and daily time-lapse videos. It is a 200km/3.5h drive each way on a narrow winding hilly (and for the last 30km, gravel) road to visit the weather station in person if something breaks.

The setup consists of two Raspberry Pi 2B computers running on a UPS (an APC Back-UPS Pro 550).
* Pi-1 manages the internet connection - 3G via a Sierra Wireless AirCard USB 306 and a roof mounted directional yagi antenna. It started out with a  500MB/month data cap in 2015 but its about 2GB now. It runs the following zxweather components:
  * PostgreSQL database
  * RabbitMQ message broker
  * Davis logger
  * Image logger
  * Weather Push client streaming data to Hamilton
* Pi-2 runs:
  * time-lapse-logger
  * Local Web UI and WebSocket Server accessible over public WiFi (no internet available over this WiFi of course)

The RabbitMQ message broker is used for broadcasting live data in this setup to reduce SD card wear. Instead of writing live data to the database every 2.5 seconds the davis-logger broadcasts it via RabbitMQ where all the components that need it (image logger, WeatherPush client, WebSocket Server) can get it.

Pi-1 does crash from time to time (maybe once or twice a year). When this happens Pi-2 will automatically power-cycle Pi-1 via a TP-Link Kasa smart plug.

### Hamilton, Waikato, New Zealand
A wireless Vantage Pro2 Plus with a Leaf & Soil Station at the authors home.

The following components run on the home server:
* PostgreSQL database
* Davis logger
* WOW updater pushing data to the UK MetOffice WOW system (which is used by the NZ MetService)
* WeatherPush Server receiving data from Port Charles, Coromandel
* WeatherPush Client streaming data to Fremont

At times wh1080d was also running feeding data into the database from an old FineOffset WH1080 but this station was retired a few years now.

### Fremont, California, United States
A small Linode VPS. It runs:
* PostgreSQL database
* WeatherPush Server receiving data from Hamilton and Port Charles (via Hamilton)
* WebSocket Server
* Web UI - this is http://weather.zx.net.nz

The California location was originally chosen because it was the closest Linode offered to New Zealand back in 2012. There are closer locations available now but zxweather handles the distance fine so there is little incentive to move everything.