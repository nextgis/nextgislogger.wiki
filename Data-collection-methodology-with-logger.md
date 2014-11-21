##Preparation

1. Download and install latest APK (currently [1.1.3](https://www.dropbox.com/s/zqxd81y22t4ryig/GSM-Logger-1.1.3.apk?dl=0))

2. Download and copy to device's sdcard categories.csv ([msk](https://gist.github.com/simgislab/c176975ef43444c103f8), spb, ekb, kzn, vog). You can use this [script](https://gist.github.com/simgislab/eef8efbf8a76e2d9212e).

##Logging

The log in being written at the background continuosly.

Logger is started before and finished after any marks are captured.

##Marking

![](http://m-d.me/img/ss/20141121-535-29kb.jpg)

Three marks are captured for the start station (2,3,4), three marks for the destination (1,2,3) and 4 for intermediate.

###At the start station

1. Wait for the train at the very center of the station.

2. Before train stops, press <code>Start logger</code>

3. Start entering station name and select <code>Station name 2</code>. Hit <code>Mark</code> after train stops completely.

4. Enter the train, start entering station name and select <code>Station name 3</code>. Hit <code>Mark</code> when train starts moving.

5. Start entering station name and select <code>Station name 4</code>. Wait for train to pass the end of the station. Hit <code>Mark</code> right after that.

6. Go to next section

###At the intermediate stations

1. Start entering next station name and select <code>Next station name 1</code>. Wait for train to pass the start of the next station. Hit <code>Mark</code> right after that.

2. Start entering station name and select <code>Station name 2</code>. Hit <code>Mark</code> after train stops completely.

3. Start entering station name and select <code>Station name 3</code>. Hit <code>Mark</code> when train starts moving.

4. Start entering station name and select <code>Station name 4</code>. Wait for train to pass the end of the station. Hit <code>Mark</code> right after that.

5. Repeat from 1.

###At the destination station

1. Start entering next station name and select <code>Next station name 1</code>. Wait for train to pass the start of the next station. Hit <code>Mark</code> right after that.

2. Exit the train after full stop and capturing <code>Station name 2</code>.

3. On exit, start entering station name and select <code>Station name 3</code>. Wait until the doors are closed.  Hit <code>Mark</code> when train starts moving.

4. <code>Stop logger</code>

##Notes

* Logger should be started before the first mark
* Logger should be stopped after the last mark
* Data is being collected only while on the train


