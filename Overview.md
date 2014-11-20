**GSM/3G log structure**

currently unstable

* ID - category ID from categories file ([more](https://github.com/nextgis/gsm_logger/issues/3)).
* Name - category name from categories file ([more](https://github.com/nextgis/gsm_logger/issues/3)), otherwise manually inputed name
* User - identification string from preferences ([issue #6](https://github.com/nextgis/gsm_logger/issues/6)).
* TimeStamp - unix timestamp (convert with [this](http://www.epochconverter.com)). Not unique. Example: 1409513090236
* NetworkGen - current network generation (2G/3G/4G) ([more](https://en.wikipedia.org/wiki/History_of_mobile_phones))
* NetworkType - current network type (EDGE/GPRS/UMTS/HSPA...)
* Active - 1 if this Base Station is the active one, MCC-MNC-LAC-CID of active BS if this is neighbour BS.
* MCC - Mobile Country Code ([more](http://en.wikipedia.org/wiki/Mobile_country_code)). Example: 284
* MNC - Mobile Network Code ([more](http://en.wikipedia.org/wiki/Mobile_country_code)). Example: 5
* LAC - Location Area Code ([more](http://en.wikipedia.org/wiki/Mobility_management#Location_area)). Example: 380433
* CID - Cell ID ([more](http://en.wikipedia.org/wiki/Cell_ID)). Example: 5599
* PSC - Primary Scrambling Code for 3G network. Correct values: 0..511. Example: 145
* RSSI - Received signal strength indication or simply signal power ([more](http://en.wikipedia.org/wiki/Received_signal_strength_indication)). Example: -93

**Accelerometer log structure**

* ID - category ID from categories file ([more](https://github.com/nextgis/gsm_logger/issues/3)).
* Name - category name from categories file ([more](https://github.com/nextgis/gsm_logger/issues/3)), otherwise manually inputed name
* User - identification string from preferences ([issue #6](https://github.com/nextgis/gsm_logger/issues/6)).
* TimeStamp - unix timestamp (convert with [this](http://www.epochconverter.com)). Not unique. Example: 1409513090236
* Type - "Raw" if accelerometer sensor used, "Linear" if linear accelerometer used (if device has one)
* X - acceleration by X-axis in m/s2
* Y - acceleration by Y-axis in m/s2
* Z - acceleration by Z-axis in m/s2

* Notes: *
Logger 1 uses "ServiceLog" as Name and null as ID.