**Cell (GSM/3G) log structure**

* ID - category ID from categories file ([more](https://github.com/nextgis/gsm_logger/issues/3)).
* Name - category name from categories file ([more](https://github.com/nextgis/gsm_logger/issues/3)), otherwise manually inputed name
* User - identification string from preferences ([issue #6](https://github.com/nextgis/gsm_logger/issues/6)).
* TimeStamp - unix timestamp (convert with [this](http://www.epochconverter.com)). Not unique. Example: 1409513090236
* DateTime - Human-readable datetime. Not unique. Example: 16.07.2015 22:00:11
* NetworkGen - current network generation (2G/3G/4G) ([more](https://en.wikipedia.org/wiki/History_of_mobile_phones))
* NetworkType - current network type (EDGE/GPRS/UMTS/HSPA...)
* Active - 1 if this Base Station is the active one, MCC-MNC-LAC-CID of active BS if this is neighbour BS.
* MCC - Mobile Country Code ([more](http://en.wikipedia.org/wiki/Mobile_country_code)). Example: 284
* MNC - Mobile Network Code ([more](http://en.wikipedia.org/wiki/Mobile_country_code)). Example: 5
* LAC - Location Area Code ([more](http://en.wikipedia.org/wiki/Mobility_management#Location_area)). Example: 380433
* CID - Cell ID ([more](http://en.wikipedia.org/wiki/Cell_ID)). Example: 5599
* PSC - Primary Scrambling Code for 3G network. Correct values: 0..511. Example: 145
* Power - [RSSI](http://en.wikipedia.org/wiki/Received_signal_strength_indication) for 2G / [RSCP](http://en.wikipedia.org/wiki/Received_signal_code_power) for 3G - signal power. Example: -93

**Sensor log structure**

* ID - category ID from categories file ([more](https://github.com/nextgis/gsm_logger/issues/3)).
* Name - category name from categories file ([more](https://github.com/nextgis/gsm_logger/issues/3)), otherwise manually inputed name
* User - identification string from preferences ([issue #6](https://github.com/nextgis/gsm_logger/issues/6)).
* TimeStamp - unix timestamp (convert with [this](http://www.epochconverter.com)). Not unique. Example: 1409513090236
* DateTime - Human-readable datetime. Not unique. Example: 16.07.2015 22:00:11
* Type - "Raw" if accelerometer sensor used, "Linear" if linear accelerometer used (if device has one)
* Accel_X - acceleration by X-axis in m/s2
* Accel_Y - acceleration by Y-axis in m/s2
* Accel_Z - acceleration by Z-axis in m/s2
* Azimuth - angle between the magnetic north direction and the Y-axis, around the Z-axis (0 to 359). 0=North, 90=East, 180=South, 270=West
* Pitch - rotation around X-axis (-180 to 180), with positive values when the Z-axis moves toward the Y-axis.
* Roll - rotation around the X-axis (-90 to 90) increasing as the device moves clockwise
* Magnetic - measure the ambient magnetic field in the X, Y and Z axis. Value in micro-Tesla (uT).
* Gyro_X - Angular speed around the X-axis in radians/second
* Gyro_Y - Angular speed around the Y-axis in radians/second
* Gyro_Z - Angular speed around the Z-axis in radians/second
* GPS_Lat - Latitude, in degrees
* GPS_Lon - Longitude, in degrees
* GPS_Alt - Altitude above the WGS 84 reference ellipsoid, in meters
* GPS_Accuracy - GPS fix accuracy as the radius of 68% confidence, in meters
* GPS_Speed - Speed, in meters/second
* GPS_Bearing - Bearing is the horizontal direction of travel of this device, and is not related to the device orientation, in degrees
* Audio - Noise level, in decibel.

**External log structure**

* ID - category ID from categories file ([more](https://github.com/nextgis/gsm_logger/issues/3)).
* Name - category name from categories file ([more](https://github.com/nextgis/gsm_logger/issues/3)), otherwise manually inputed name
* User - identification string from preferences ([issue #6](https://github.com/nextgis/gsm_logger/issues/6)).
* TimeStamp - unix timestamp (convert with [this](http://www.epochconverter.com)). Not unique. Example: 1409513090236
* DateTime - Human-readable datetime. Not unique. Example: 16.07.2015 22:00:11
* Other columns, you define yourself. See [wiki-page](https://github.com/nextgis/nextgislogger/wiki/External-sensors-(Arduino)) for more info.

**device_info.txt**

* Manufacturer
* Brand
* Model
* Product
* Android version
* API version
* Kernel version
* Radio firmware version
* Logger version name
* Logger version code

**Notes:**
* Logger 1 uses "ServiceLog" as Name and empty string ("") as ID.