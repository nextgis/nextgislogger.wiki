**GSM Logger is a productive logger for GSM/3G signal and some sensors**

GSM Logger has two loggers:

* Logger 1. Continuously collects GSM data (LAC/CID, signal strength, neighbours, etc.) and stores it in the log. This is a service.
* Logger 2. Allows to collect GSM data discretely, on user demand.

These two loggers can work separately (either Logger 1 or Logger 2) or in parallel.

GUI:

* Start/Stop button for Logger 1. Clicking starts or stops writing the log.
* Mark button for Logger 2. Clicking opens the window with the text field, where one can enter some text.

Settings:

* Choose logging period in seconds

Results:

* Logger 1 produces Log 1
* Logger 2 produces Log 2

Field structure:

The same for both logs.

* NAME - used only for Log 2
* Timestamp - date and time down to miliseconds
* CID - CellID
* LAC - local area code
* Power - signal power
* Neighbors - information about neighboring cells

Notes:

* Log 2 can have timestamps that are misaligned with Log 1 timestamps.

Questions:

* In case of neighbors, should we write them as separate data points with the same time?