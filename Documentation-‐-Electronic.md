# Documentation - Electronic

## Overview of subsystems
- LED blinking circuit
- Color sensor power control 
- Button isolation circuit
- Interconnects for sensors etc. 

## LED blinking circuit
Astable multivibrator using a single Schmitt trigger and an RC circuit. 
The LED is driven by the 4093B and in series with a transistor connected to Pico's GPIO pin to allow enable/disabling the LED. 
Include a pulldown for the transistor. The actual transistor gain H_fe was lower than expected during testing, so the gate resistor had to be decreased. 

## Color sensor power control 
Use the ZVN430A NMOS transistor to low-side switch the ground pin of the color sensor. 
Include a pulldown for the MOSFET gate.

The color sensor needs to be on a separate I²C bus because otherwise when the ground pin is low-side switched it will try and draw power from the I²C data and clock pins, causing "EIO" errors on the Raspberry Pi Pico side. 

## Button isolation circuit 
The button needs to be debounced and isolated from the microcontroller. One of the 4093B inverting Schmitt triggers is used for this. 

## Interconnects
I/O pins were chosen for functionality (in the case of I²C buses), then convenience.

A table of connections is below. [TBC]