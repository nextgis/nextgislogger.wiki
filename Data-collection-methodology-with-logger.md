##Preparation

1. Download and install latest APK (currently [1.1.3](https://www.dropbox.com/s/zqxd81y22t4ryig/GSM-Logger-1.1.3.apk?dl=0))

2. Download and copy to device's sdcard categories.csv ([msk](https://gist.github.com/simgislab/c176975ef43444c103f8), spb, ekb, kzn, vog)

##Logging

If you just started (at the first station):

1. Wait for the train at the very center of the station.

2. Before train stops, press <code>Start logger</code>

3. Start entering station name and select <code>Station name 2</code>. Hit <code>Mark</code> after train stops completely.

4. Enter the train, start entering station name and select <code>Station name 3</code>. Hit <code>Mark</code> when train starts moving.

If you continue from the previous station and entering next: 

3. Start entering next station name and select <code>Next station name 1</code>. Wait for train to pass the start of the next station. Hit <code>Mark</code> right after that.

4. Start entering station name and select <code>Station name 2</code>. Hit <code>Mark</code> after train stops completely.

5. Start entering station name and select <code>Station name 3</code>. Hit <code>Mark</code> when train starts moving.

6. Start entering station name and select <code>Station name 4</code>. Wait for train to pass the end of the station. Hit <code>Mark</code> right after that.

7. Repeat from 3.

On exit:

4. Exit the train after full stop and capturing <code>Station name 2</code>.

5. On exit, start entering station name and select <code>Station name 3</code>. Wait until the doors are closed.  Hit <code>Mark</code> when train starts moving.

6. <code>Stop logger</code>

##Notes

* Logger should be started before the first mark
* Logger should be stopped after the last mark
* Data is being collected only while in the train

![](http://m-d.me/img/ss/20141119-1af-22kb.jpg)
