####About
NextGIS Logger is a productive data logger for GSM/3G signal, GPS and some sensors for Android 3.0+ devices. It's open source project under [GPLv2 license](http://www.gnu.org/licenses/gpl-2.0.html). 

NextGIS Logger provides two ways of data collecting:

* Logger 1. Continuously collects GSM/3G data (LAC/CID, PSC, signal strength, neighbours, etc.), GPS and sensors' data and stores it in the Log 1 (see below). This is an Android service.
* Logger 2. Allows to collect GSM/3G data, GPS and sensors' data discretely, on user demand.

These two loggers can work separately (either Logger 1 or Logger 2) or in parallel.

####Notes
* Log 2 can have timestamps that are misaligned with Log 1 timestamps.
* Both loggers have aligned timestamps between network data and sensors data.

####Authors
Project started by [Nikita Kirin](https://github.com/NikitaFeodonit) and currently maintained by [Stanislav Petriakov](https://github.com/4eRTuk). Visit [website](http://nextgis.com) for more info or you can ask your questions by [email](mailto:info@nextgis.com).