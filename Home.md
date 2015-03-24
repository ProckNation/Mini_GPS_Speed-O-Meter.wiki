# The Mini GPS Speed-O-Meter
This is the wiki for the Mini GPS Speed-O-Meter by ProckNation Labs, a slimmed down version of the original Arduino GPS Speed-O-Meter.

## Project Basics

### Project Purpose
This project will be used in vehicles with malfunctioning speedometers or by people that just like to know exactly how fast they are moving.  This project can also be used by other projects needing GPS data by using the Bluetooth interface or the 5v serial UART interface which can be converted to a RS-232 connection if needed.

### Main Parts and Features of the Mini Speed-O-Meter
* Uses an Arduino Mega 2560 as the MCU due to it having four serial UART's.
* Uses an Adafruit Ultimate GPS as the GPS receiver.
* There will be a connector to allow an external GPS receiver antenna.
* Uses a 20x4 backlit LCD as the main display.
* Will have SparkFun Bluetooth Mate Gold for wireless connectivity.
* Will use an Adafruit Power Switch to allow the Speed-O-Meter to turn itself off after a period of time after the power has been disconnected.  More about this in the Auto-off section of the wiki.
* Will use a SparkFun PowerCell to manage the power sources of the project whether it be by USB power or LiPo battery power.

## Test Header