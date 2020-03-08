To overcome soldering difficulties this project uses standard, through-hole type components. All the parts of this PCB can solder using regular 30W - 40W soldering iron, or by using a general-purpose soldering station.

**Note:** 
- While assembling the PCB, make sure to solder all Arduino pin headers from the top side of the PCB. 

- To avoid short-circuits we recommend placing insulation tapes to the _whites squares_ marked at the bottom side of the PCB. 

![Bottom side of the PCB.](https://raw.githubusercontent.com/wiki/dilshan/avr-hv2/images/pcb-solder-bottom.jpg)

## Preparing Arduino Mega 2560 board

Before connecting the AVR-HV2 shield, make sure to load the [Arduino sketch](https://github.com/dilshan/avr-hv2/blob/master/firmware/hvprog2-firmware/hvprog2-firmware.ino) into the board. [_Arduino IDE_ version 1.8](https://www.arduino.cc/en/Main/Software), or a newer version can be used to transfer a _sketch_ into the board. 

![Arduino board with shield](https://raw.githubusercontent.com/wiki/dilshan/avr-hv2/images/hv2-arduino-shield.jpg)

After loading the sketch, disconnect the board from the PC and install the AVR-HV2 shield into the Arduino Mega board. As a next step, connect 12V power supply unit and USB cable into the Arduino board.

![Arduino connections](https://raw.githubusercontent.com/wiki/dilshan/avr-hv2/images/arduino-mega-connections.jpg)

Once the power is applied, wait for 10 - 15 seconds to boot the firmware. Also, before using the programmer, close the _Arduino IDE_ to release the allocated COM port. 