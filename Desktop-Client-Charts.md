This page provides a very brief overview of the charting feature which allows plotting charts with any timespan and selection of variables:

![New Image](http://fremont.zx.net.nz/~david/github_images/new_chart.png)

With aggregates you can, for example, plot an hourly average or a daily high instead of just the 5 minute data points. For rainfall you can also use Sum (total rain over the grouping period) or a Running Total.

![Example Chart](http://weather.zx.net.nz/s/sb/desktop/images/chart.png)

The charts themselves are interactive. Points will be highlighted on mouse-over with their values tagged on the axes (pictured). You can also zoom or pan the entire chart or just individual axes. You can change the style of a graph by double-clicking on it:

![Graph Style](http://weather.zx.net.nz/s/sb/desktop/images/graph_style.png)

Or you can right-click on a graph for some more options:

![Graph context menu](http://weather.zx.net.nz/s/sb/desktop/images/chart_ctx.png)

You can add extra graphs by right-clicking on the X axis and choosing "Add Graph...":

![Add Graph](http://weather.zx.net.nz/s/sb/desktop/images/add_graph.png)

You can also add additional X axes to the graph with different timespans. This allows you to do things like plotting this years rainfall on top of last years.

Once you're done making a chart you can save it as an image (png, bmp, jpeg) or a vector graphic (svg, pdf). Or you can copy&paste it somewhere.

## Examples

### Simple Chart of Wireless Reception
1 hour average wireless reception over an entire year:
![Bad ISS Reception](http://fremont.zx.net.nz/~david/github_images/bad_iss_receipt.png)

### Multiple Datasets
This chart shows a running total of rainfall for the years 2015-2021. Resolution is hourly making for a bit over 50,000 data points all up. The chart mouse tracker is turned on highlighting points under the cursor and tagging their values on the X and Y axes. Only the X axis for the 2021 dataset is turned on. Later versions of the software support customising the tick label format to allow, for example, the year to be hidden.

![Yearly rainfall with axis tags](http://fremont.zx.net.nz/~david/github_images/yearly_rainfall_with_tags.png)

The data sets are:

![Data Sets](http://fremont.zx.net.nz/~david/github_images/yearly_rainfall_datasets.png)