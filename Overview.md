**Log structure**

currently unstable

* timestamp - unix timestamp (convert with [this](http://www.epochconverter.com)). Not unique. Example: 1409513090236
* active - 1 if this basestation is the active one, 0 if this is neighbour basestation.
* MCC - Mobile Country Code ([more](http://en.wikipedia.org/wiki/Mobile_country_code)). Example: 284
* MNC - Mobile Network Code ([more](http://en.wikipedia.org/wiki/Mobile_country_code)). Example: 5
* LAC - Location Area Code ([more](http://en.wikipedia.org/wiki/Mobility_management#Location_area)). Example: 380433
* CID - Cell ID ([more](http://en.wikipedia.org/wiki/Cell_ID)). Example: 5599
* RSSI - Received signal strength indication or simply signal power ([more](http://en.wikipedia.org/wiki/Received_signal_strength_indication)). Example: -93