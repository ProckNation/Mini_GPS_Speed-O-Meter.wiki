# The Switches
Here is a listing of switches that will be used in this project.  Most of the switches act as inputs to tell the Arduino to act a certain way or to physically connect/disconnect power to parts of the project, i.e. SW3 will turn on/off power to the Bluetooth module and also set an Arduino input high to tell the Arduino that the Bluetooth module has been powered down and not to try to talk to it and expect a response.

## Switch Names and Functions Listing Table

| Name | Function |
| --- | --- |
| SW1 | Main power switch, three position |
| SW2 | Bluetooth power switch, three throws |
| SW3 | LCD backlight power switch |

## Switch Functions - Detailed

### SW1 - The Power Switch
For this project, I am trying a different way to control the power. I am going to use a three position switch, On/Off/Auto. This is the first time I am using this design in a project. I am able to use this design because for the first time I am using the SparkFun PowerCell to power the project. The PowerCell has a soft switch 