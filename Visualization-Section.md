### Tools and Methodology
This section utilizes [PyGWalker](https://github.com/Kanaries/pygwalker), a Python library designed for creating interactive visualizations. It works by connecting to the uploaded dataset and generating time-series charts that can be customized using filters, aggregation methods, and time intervals. The library allows for seamless adjustments to variables, making it straightforward to explore and refine the visualizations.

It is particularly effective for analyzing environmental data, such as particulate matter (PM 2.5 and PM 10), atmospheric pressure, humidity, and temperature. Its user-friendly design supports data exploration, making it easier to uncover patterns and gain insights.

### Visual Example
[[images/screenshot_05.png]]
_Time-series visualization of PM 2.5 and PM 10 over a selected timeframe._

### Time-Series Customization Features
**The Visualization section displays a time-series chart, offering flexible options to customize the view:**
* **Time Interval Aggregation:** Default aggregation intervals are available, with the option to define a custom interval if needed.
* **Filters:** Multiple filters can be applied to refine the data and generate the desired time-series view.
* **Aggregation Type:** The desired aggregation type can be selected from a dropdown menu.
* **Y-Axis Variables:** Several variables are available to be displayed on the y-axis.
* **Detailed Insights:** Hovering over any data point reveals additional details, including measurement values and the corresponding date and year of registration.

[[images/screenshot_08.png]]