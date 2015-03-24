# The Mini GPS Speed-O-Meter
This is the wiki for the Mini GPS Speed-O-Meter by ProckNation Labs, a slimmed down version of the original Arduino GPS Speed-O-Meter.

## Mini Speed-O-Meter Project Basics

### Mini Speed-O-Meter Project Purpose
This project will be used in vehicles with malfunctioning speedometers or by people that just like to know exactly how fast they are moving.  This project can also be used by other projects needing GPS data by using the Bluetooth interface or the 5v serial UART interface which can be converted to a RS-232 connection if needed.

### Main Parts and Features of the Mini Speed-O-Meter Project
I will include a BOM (bill of materials) table at the end of the wiki that will include all the part numbers and URLs of where I sourced all the parts.
* Uses an Arduino Mega 2560 as the MCU due to it having four serial UART's.
* Uses an Adafruit Ultimate GPS Breakout as the GPS receiver.
* There will be a connector to allow an external GPS receiver antenna.
* Uses a 20x4 back lit LCD as the main display.
* Will have a SparkFun Bluetooth Mate Gold for wireless Bluetooth connectivity.
* Will use an Adafruit Power Switch to allow the Speed-O-Meter to turn itself off after a period of time after the power has been disconnected.  More about this in the Auto-off section of the wiki.
* Will use a SparkFun PowerCell to manage the power sources of the project whether it be by USB power or LiPo battery power.
* The LiPo battery is from SparkFun. It is a 2000mAh, 3.7v, 7.4Wh, polymer lithium ion battery.