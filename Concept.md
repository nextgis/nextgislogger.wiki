**GSM Logger is a productive logger for GSM/3G signal and some sensors**

GSM Logger has two loggers:

* Logger 1. Continuously collects GSM/3G data (LAC/CID, signal strength, neighbours, etc.), accelerometer data and stores it in the Log 1 (see below). This is a service.
* Logger 2. Allows to collect GSM/3G data, accelerometer data discretely, on user demand.

These two loggers can work separately (either Logger 1 or Logger 2) or in parallel.

GUI:

* "Start/Stop logging" button for Logger 1. Clicking starts or stops writing the Log 1.
* EditText field and "Save Mark" button for Logger 2. Entering text in field and clicking button saves mark to Log 2.
* Text fields for summary and information.

Settings:

* Identification string (optional) - input your firstname or lastname or whatever you need to assign records in log with it
* Set period - choose logging period in seconds
* Use categories file - use presets for mark names from file (more)
* Select categories file - select path to categories file
* Enable accelerometer data - enable accelerometer to logging
* Use linear accelerometer - use linear accelerometer sensor instead default (available if device has one)
* Try use API 17+ to find nearby cells - use new method from API 17 to get all cells around. It includes correct MNC/MCC for all cells.

Results:

All logs are located in default external storage in "gsm_logger" directory.
* Logger 1 produces Log 1 called "gsm_time_log.csv" with Network info and "sensor_time_log.csv" with Accelerometer info.
* Logger 2 produces Log 2 called "gsm_time_mark.csv" with Network info and "sensor_time_mark.csv" with Accelerometer info.

Field structure:

[See log structure](https://github.com/nextgis/gsm_logger/wiki/Overview)

Notes:

* Log 2 can have timestamps that are misaligned with Log 1 timestamps.
* Both loggers have aligned timestamps between network data and accelerometer data.
Questions:

* In case of neighbors, should we write them as separate data points with the same time?