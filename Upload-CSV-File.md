The application allows users to upload datasets in CSV format containing time-series data from monitoring stations.

Example CSV input file can be obtained from [./data](https://github.com/evg-mar/eda_streamlit_meterac/tree/main/data) and/or [www.meter.ac](https://www.meter.ac/).

### Uploading Data Guide
[[images/screenshot_02.png]]
Uploading a CSV file can be easily done by dragging and dropping the file into the upload area or using the browse option to select it from the device.

<br>

[[images/screenshot_03.png]]
Once the file is uploaded correctly, the loaded file will appear on the left sidebar, and the dataset will be shown on the right side of the screen. The screenshot above illustrates this view, showing the correct placement of both the file and dataset in the interface.

### Requirements
**For proper functionality, the CSV file must contain the following fields:**
* datatime (string or pandas datatime);
* pm_2.5 (float);
* pm_10.0 (float);
* temperature (float);
* himidity (float).