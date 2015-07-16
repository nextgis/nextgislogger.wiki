####Requirements
Your device must be running Android 3.0+ (Honeycomb) and must have proper sensors to collect needed data.

####Installation
You can install latest NextGIS Logger version from [Google Play](https://play.google.com/store/apps/details?id=com.nextgis.logger) or download any other preferred version [directly](https://www.dropbox.com/sh/dey38sc1yr71e2l/AADQJWfmufap8itxzfi-sibLa?dl=0). If you install apk directly, you have to turn on "Unknown sources" in your system settings under "Security" section.

####GUI
After installation shortcut will be created in launcher and you can start using NextGIS Logger. There are 3 basic screens/activities:

+ Main Activity:
    * Sessions
        * "Open/Close" button for new session. Clicking creates new directory with specified name and saves all data to it. Current session can't be closed until logger is stopped.
        * Manage. Opens sessions screen. See below.
    * Modes
        * "Start/Stop logging" button for Logger 1. Clicking starts or stops writing the Log 1. Logger can't be started until at least one session is opened.
        * "Markers" button for Logger 2. Clicking button opens markers activity. Activity can't be started until at least one session is opened.
    * Text fields for summary and information.

[[http://4ert.biz/public_images/logger_main.jpg | height = 480px]]


+ Markers Activity:
    * Search view in action bar. Entering text filters names from categories file.
    * Plus button popups dialog to add new mark with ID and name.
    * Bluetooth button shows external sensors are disconnected.
    * Items in ListView. Clicking on item saves mark to Log 2.

[[http://4ert.biz/public_images/logger_marks.png | height = 480px]]


+ Sessions Activity:
    * List of checkable sessions
    * Select all. Selects / deselects all sessions.
    * Share action. Shares selected sessions in various applications.
    * Delete action. Deletes selected sessions from device.

[[http://4ert.biz/public_images/logger_sessions.jpg | height = 480px]]

####Settings
* Main:
    * Identification string (optional) - input your firstname or lastname or whatever you need to assign records in log with it
    * Set period - choose logging period in seconds
    * Try use API 17+ to find nearby cells - use new method from API 17 to get all cells around. It includes correct MNC/MCC for all cells.
    * Keep screen on - Keeps Markers screen on.
* Marks:
    * Load mark name presets from file... - select path to load categories file from
    * Use vol +/- buttons - save previous/next mark from list just by volume buttons!
* Sensors:
    * GPS - enable GPS data
    * Accelerometer - enable accelerometer data to logging
    * Linear accelerometer - use linear accelerometer sensor instead default (available if device has one)
    * Magnetometer - enable magnetometer data to logging
    * Orientation - enable orientation data to logging
    * Gyroscope - enable gyroscope data to logging
    * Audio (mic) - enable audio data (from microphone)
* Sensors:
    * Enable external data - enable Arduino sensors
    * Select Bluetooth paired device - select Arduino device with bluetooth to pair

####Results
All logs are located in each session's directory, called as in new session dialog prompted.
All sessions directories are located in default external storage in "nextgis_logger" directory.
* device_info.txt created when new session is opened. It's file with info about device.
* Logger 1 produces Log 1 called "cell_time_log.csv" with Network info, "sensor_time_log.csv" with Sensors info, "external_time_log.csv" with external data.
* Logger 2 produces Log 2 called "cell_time_mark.csv" with Network info, "sensor_time_mark.csv" with Sensors info, "external_time_mark.csv" with external data.