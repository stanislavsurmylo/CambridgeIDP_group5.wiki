# Documentation - Electronic

## Design Goals
The goal is to design an interconnect board to interface the Pico with the sensors, inputs, etc. needed to complete the competition objective. 
The board should adhere to the requirements of the competition specification.
It should be designed to efficiently make use of the I/O pins available, and with expandability to allow maximum freedom in software/mechanical teams' design. 

## Overview of subsystems
- LED blinking circuit
- Color sensor power control 
- Button isolation circuit
- Interconnects for sensors etc. 

## LED blinking circuit
Astable multivibrator using a single Schmitt trigger and an RC circuit. 
The LED is driven by one gate of the 4093B quad Schmitt NAND and in series with a transistor connected to Pico's GPIO pin to allow enable/disabling the LED. 
An 100K pulldown R3 for the transistor base is provided. The actual transistor gain H_fe was lower than expected during testing, so the gate resistor R2 had to be decreased. 

<img width="1070" height="668" alt="image" src="https://github.com/user-attachments/assets/0c995398-eee6-4b75-884a-1bc2392484f1" />

## Color sensor power control 
The ZVN430A NMOS transistor is used to low-side switch the ground pin of the color sensor, with the red warning LED in parallel. 
An 100K pulldown R4 is connected to the MOSFET gate. R5 limits the current from the microcontroller pin into the MOSFET when switching.

The color sensor needs to be on a separate I²C bus as the other sensors because otherwise when it is not powered on it will interfere with the I²C data and clock pins, causing "EIO" errors on the Raspberry Pi Pico. 

<img width="819" height="872" alt="image" src="https://github.com/user-attachments/assets/c850b29a-1192-4e54-b463-6de903209fdb" />

## Button isolation circuit 
The button needs to be debounced and isolated from the microcontroller. One of the 4093B inverting Schmitt triggers is used for both these purposes. 

<img width="657" height="337" alt="image" src="https://github.com/user-attachments/assets/b3720854-f973-473a-92f2-cf1508fbbb26" />

## Interconnects
I/O pins were chosen for functionality (in the case of I²C buses), then convenience.

The line sensors could be directly connected to the processor since they have onboard analog signal processing. 

I²C based sensors (ToF distance sensors, color sensors) operate at logic level voltages and only pull-down due to the nature of the I²C bus, so they could be directly connected to the bus. 

## Pin assignments/mapping
A table of connections is below. [TBC]

## Notes
Connector positions for analog ultrasonic sensor and microswitches ("crash switches") are populated but not electrically connected to signal pins. This leaves 2 gates free on the 4093B Schmitt trigger. 

The only important detail of physical layout is the pin header spacing to connect to the Pico: 2 rows of 20 2.54mm pitch pins with a 48.26 mm center-center parallel distance (i.e. 20 holes inclusive on a standard protoboard). Otherwise, circuit layout is arbitrary as long as the electrical connections are the same. 