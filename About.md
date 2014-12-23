####About
NextGIS Logger is a productive logger for GSM/3G signal and some sensors. 
NextGIS Logger has two loggers:

* Logger 1. Continuously collects GSM/3G data (LAC/CID, PSC, signal strength, neighbours, etc.), sensors' data and stores it in the Log 1 (see below). This is a service.
* Logger 2. Allows to collect GSM/3G data, sensors' data discretely, on user demand.

These two loggers can work separately (either Logger 1 or Logger 2) or in parallel.

####GUI:
+ Main Activity:
    * Sessions
        * "Open/Close" button for new session. Clicking creates new directory with specified name and saves all data to it. Current session can't be closed until logger is stopped.
        * Manage. Opens sessions screen. See below.
    * Modes
        * "Start/Stop logging" button for Logger 1. Clicking starts or stops writing the Log 1. Logger can't be started until at least one session is opened.
        * "Markers" button for Logger 2. Clicking button opens markers activity. Activity can't be started until at least one session is opened.
    * Text fields for summary and information.

+ Markers Activity:
    * Edit text field in action bar. Entering text filters names from categories file or shows entered text.
    * Items in ListView. Clicking on item saves mark to Log 2.

+ Sessions Activity:
    * List of checkable sessions
    * Select all. Selects / deselects all sessions.
    * Share action. Shares selected sessions in various applications.
    * Delete action. Deletes selected sessions from device.

####Settings:
* Main:
    * Identification string (optional) - input your firstname or lastname or whatever you need to assign records in log with it
    * Set period - choose logging period in seconds
    * Use categories file - use presets for mark names from file ([more](https://github.com/nextgis/nextgislogger/issues/3))
    * Load mark name presets from file... - select path to load categories file from
    * Try use API 17+ to find nearby cells - use new method from API 17 to get all cells around. It includes correct MNC/MCC for all cells.
    * Keep screen on - Keeps Markers screen on.
* Sensors:
    * Enable accelerometer data - enable accelerometer data to logging
    * Use linear accelerometer - use linear accelerometer sensor instead default (available if device has one)
    * Enable magnetometer data - enable magnetometer data to logging
    * Enable orientation data - enable orientation data to logging
    * Enable gyroscope data - enable gyroscope data to logging

####Results:
All logs are located in each session's directory, called as in new session dialog prompted.
All sessions directories are located in default external storage in "nextgis_logger" directory.
* device_info.txt created when new session is opened. It's file with info about device.
* Logger 1 produces Log 1 called "cell_time_log.csv" with Network info and "sensor_time_log.csv" with Sensors info.
* Logger 2 produces Log 2 called "cell_time_mark.csv" with Network info and "sensor_time_mark.csv" with Sensors info.

####Field structure:
[See log structure](https://github.com/nextgis/nextgislogger/wiki/Data-structures)

####Notes:
* Log 2 can have timestamps that are misaligned with Log 1 timestamps.
* Both loggers have aligned timestamps between network data and sensors data.