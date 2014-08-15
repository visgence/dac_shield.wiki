Welcome to the dac_shield wiki!

_This is a work in progress. If you have a specific question which isn't answered here, please leave a comment and we'll add it in!_

Hardware Overview
=================
__TODO: link to rev 3 and rev 4 photos__

## Differences Between Rev3 and Rev4
* Adjustment potentiometer - The direction of the adjustment pot has changed. In Rev 4, turning the pot clockwise increases gain and turning counter-clockwise decreases gain. The pot has also been labeled with a "+" and "-" in Rev 4
* Minor routing changes, improved silkscreen size and clarity

Connecting and Testing the Power DAC Shield
===========================================
Equipment Needed:
* Power DAC Shield
* Dual-output power supply or two batteries
* Arduino Uno, Duemilanove, Mega, or compatible board
* Oscilloscope

## Battery Wiring
The easiest way to get a dual output power supply is to connect two 9 or 12v batteries in series where the middle junction is ground. 


## Basic Split Rail/Voltage Power Supply
The most common split rail power supply uses a 12V center tapped transformer, bridge rectifier and large filtering capacitors.
![](http://static.visgence.com/images/dac_shield/psu.png)   

## Connection to dual-output power supply
_If you don't have a dual-output power supply, two single-output, isolated power supplies can be used_
__TODO: Add notes about connecting the shield to two bench supplies__


## Connection Diagram
![](http://static.visgence.com/images/dac_shield/connection_diagram.png)

## Load Test Sketch
__TODO: Add instructions and notes about loading the test sketches__