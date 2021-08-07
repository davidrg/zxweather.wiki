Weather Push is a client-server application for _efficiently_ streaming weather updates from one database to another.

The problem it was originally built to solve was to get data from the [Sandy Bay Weather Station](http://weather.zx.net.nz/s/sb/) on to the internet using an old 3G modem and a 500MB/month data cap _without compromising on update frequency_.

It would have been very hard if not impossible to transmit the 1,036,800 live updates and 8,640 archive records within such a small small data cap by HTTP POSTing the data as JSON documents or query string parameters let alone FTPing text files around. So Weather Push was built.

## How it works
WeatherPush tries to send only the data that _needs_ sending and it sends as little of it as possible as compactly as possible. 

Firstly, it transmits data via a TCP or UDP socket rather than via HTTP as HTTP has quite a lot of overhead. Just the URL may be larger than the payload a lot of the time, and then there are all the headers on the request and response.

Secondly, data is transmitted in binary rather than ASCII text. This can further reduce the amount of data that needs to be transmitted - a temperature like 13.2 takes four bytes to represent in ASCII (or three if you drop the '.') where as it only takes two bytes to represent it in binary. That's two megabytes saved over the space of a month to transmit data for a single sensor.

Lastly, WeatherPush only transmits _changes_. When its sending archive records/samples the data is compared to the last sample that was transmitted and only the fields that are different are actually sent. When the server receives this data it reassembles the full record by filling in the blanks from the last sample that it received. To reduce protocol overhead a new sample will not result in data transmission - instead the sample is held until current conditions need to be sent and its tacked on to the end of that packet.

For live updates which are generated every 2.5 seconds for Davis weather station the same approach is taken - if a sensors value hasn't changed in the last 2.5 seconds then the value for that sensor doesn't need to be transmitted. If *nothing* has changed in the last 2.5 seconds then the entire live update is just thrown away and nothing at all is sent. This means that a significant portion of the ~1 million updates a month either don't need to be sent at all or if they are sent only contain updated wind speed data.

To ensure samples are transmitted in a timely manner and to recover from transmission errors (if using UDP) every 30th live update is transmitted in full. All fields are present even if nothing has changed and no update actually needs to be sent.

## TCP or UDP
WeatherPush can run over TCP or UDP. Which is "best" probably depends on network conditions and goals. UDP should use a little less data overall but occasionally a packet will go missing, arrive out of order or arrive very late. 

When a packet goes missing or arrives very late the server looses the ability to decode any further live updates it receives as each live update depends on the previous. This condition remains until a live update with all fields present is received (every 30th received from the weather station is sent in full). So a missing packet could result in live updates stopping for up to 75 seconds for a Davis station. There are plans to bring this time down significantly at some point (issue [#96](../issues/96)).

Samples are unaffected by dropped packets - the server always acknowledges to the client when a sample has been successfully received and stored. If the client doesn't receive an acknowledgement eventually the sample will be retransmitted. This means that all samples will eventually make it to the server - some may just be delayed a little.

TCP gets around all these reliability issues - packets will always arrive at their destination even if they have to be retransmitted a few times to get there. The cost is slightly more data transmitted over all - likely not enough to be a problem in most cases. This is a little bit wasteful for live updates where the data only has a lifespan of a few seconds so its not a big deal if one update goes missing.

If a weather station is setup with a camera then TCP will always be used to transmit images and their metadata even if weather data is configured to go via UDP. 

## SSH & History
Back in 2012 zxweather supported only the FineOffset WH1080 weather station. This weather station only updated current conditions every 48 seconds. So the Web UI polled for new data every 48 seconds and the predecessor to Weather Push, db_push, POSTed new data to an API the web interface provided to upload the data to the web server. This worked well enough at the time.

In 2013 a Vantage Vue was purchased. The Vue updated live data every 2.5 seconds. Doing an HTTP POST every 2.5 seconds to upload data wasn't going to work very nicely. And browsers polling for new data every 2.5 seconds was going to scale badly.

So the [[Weather Server]] and Weather Push were built. Weather Push streamed CSV-formatted data to the Weather Server via the SSH protocol for storage and the Browser connected to the Weather Server via WebSocket to receive a stream of live data.

In 2015 the Sandy Bay station was setup. The ASCII CSV-over-SSH protocol used by Weather Push at the time was probably going to be too inefficient for the tiny data cap available so the Weather Push Server and its efficient TCP/UDP binary protocol described above were built. From the day the Sandy Bay station went live it used the Binary UDP protocol to get its data back to Hamilton while Hamilton continued using the older CSV-over-SSH protocol to get the combined data from the Sandy Bay and Hamilton stations on to the web server in Fremont, CA.

In January 2016 the Sandy Bay station got a camera. This resulted in adding the Binary TCP Weather Push protocol and support for transporting images. It was going to be too hard to extend the existing CSV-over-SSH protocol to support image data mixed in to the ASCII data stream so it was at this point that the Hamilton to Fremont link switched to the Weather Push binary protocol.

Weather Push today still supports transmitting data to the Weather Server via ASCII CSV-over-SSH. Until ticket [#125](../issues/125) is done it is a more secure though less efficient option than the Weather Push Binary protocol. Its not been used in production since the end of 2015 however and the last time the code was tested was when the CSV-over-SSH protocol was extended slightly in early 2020 to support optional sensor transmitters for Davis stations. So while it _should_ still work fine there may be more bugs lurking than back in 2015 when it was still.

## Statistics
TODO: Would be nice to put some statistics here.