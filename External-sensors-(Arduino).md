# Getting started
With NextGIS Logger getting data from Arduino's sensors is simple. All you need is Arduino, Bluetooth module and some sensors! Also you need breadboard, wires and other starter stuff to build a scheme.

## Build scheme
Then you need to build your own scheme. There are a lots of manuals on Internet, so you can build whatever you want.
## Upload sketch
Finally you need a couple lines of code. Just define your data structure and pass it to Bluetooth correctly.
### Define data
It's quite simple: just define all your sensors in JSON and convert it to compact string using something like [this tool](http://jsonformatter.curiousconcept.com/). Don't forget to [escape characters](http://www.freeformatter.com/javascript-escape.html). JSON object name is sensors' position, 'short' is a short name to store in log file, 'full' and 'units' are sensors' full name and measurement units showing at live data screen. Define like this:
```
{  
    "0":{  
        "short":"Temp",
        "full":"Temperature",
        "unit":"°C"
    },
    "1":{  
        "short":"Hum",
        "full":"Humidity",
        "unit":"%"
    }
}
```
```
String pnp = "{\"0\":{\"short\":\"Temp\",\"full\":\"Temperature\",\"unit\":\"°C\"},\"1\":{\"short\":\"Hum\",\"full\":\"Humidity\",\"unit\":\"%\"}}";
```

### Main loop
In main loop get data from all of your sensors and send it to Bluetooth in one line separated each other by ';'. Keep sensors position according to defined JSON below:
```
float h = dht.readHumidity();
float t = dht.readTemperature();

bt.print(t, 0); bt.print(';');
bt.println(h, 0);
```

Feel free redefining [sample file](https://github.com/nextgis/nextgislogger/blob/master/arduino/sample_sketch.ino) for convenience.

## Android
Remaining things application does. It will get JSON from Arduino at new Bluetooth connection and store all following data.

[[http://4ert.biz/public_images/logger_live.png | height = 480px]]

# Sample
## Scheme
In sample files Arduino Uno and next scheme are used, but you can create your own configuration.

[[https://raw.githubusercontent.com/nextgis/nextgislogger/224afde4da8f006291c40f88a1e3a7fed1cfde44/arduino/sample_scheme.png | height = 480px]]
## Sketch
```
// Arduino Uno

#include <SoftwareSerial.h>
#include <DHT.h>

// DHT22 at pin 12
#define DHTPIN 12;
DHT dht(DHTPIN, DHT22);

// Bluetooth at TX = 10, RX = 11
SoftwareSerial bt(10, 11);

// order, short and full name, unit of all sensors in json
String pnp = "{\"0\":{\"short\":\"Temp\",\"full\":\"Temperature\",\"unit\":\"°C\"},\"1\":{\"short\":\"Hum\",\"full\":\"Humidity\",\"unit\":\"%\"}}";

void setup() {
  bt.begin(9600);
  dht.begin();
}

void loop() {
  if (bt.available()) {
    int val = bt.read();

    // get json
    if (val == 'h' || val == 'H') {
      bt.println(pnp);
    }

    // get data
    if (val == 'd' || val == 'D') {
      // read data from sensors
      float h = dht.readHumidity();
      float t = dht.readTemperature();

      // send it to Bluetooth
      bt.print(t, 0); bt.print(';');
      bt.println(h, 0);
    }
  }

  // delay should be lesser than Android update interval
  // NextGIS Logger interval default 100
  delay(10);
}
```