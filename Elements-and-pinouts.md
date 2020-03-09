Except for Arduino interfacing pins, all the other I/O terminals of AVR-HV2 programmer are located at the top of the PCB.

![Components of the PCB](https://raw.githubusercontent.com/wiki/dilshan/avr-hv2/images/avr-hv2-component.jpg)

1. [28-Pin DIP socket](#dip-sockets)
2. [Data terminals](#data-and-control-terminals)
3. Busy indicator
4. [Control terminals](#data-and-control-terminals)
5. [40-Pin DIP socket](#dip-sockets)

## DIP sockets

Both 28-Pin (_1_) and 40-Pin (_5_) DIP sockets can be used to connect AVR MCU into the programmer. Based on the requirements both of these sockets can be replaced with [ZIF sockets](https://www.adafruit.com/product/383), [2.54mm DIL IC sockets](https://www.adafruit.com/product/2207) or with [female headers](https://www.adafruit.com/product/4160).

When attaching the AVR MCUs, always connect **only one chip to the programmer**. This programmer is not supported for gang (multiple devices) programming. 

## Data and control terminals

These external connections can be used to program the AVR MCUs with different packaging or in different locations. 

_J1_ - Data terminal (_2_), is an 8bit bidirectional data bus and this bus is denoted as _DATA_ in datasheets.

_J2_ - Control terminal (_4_), contains I/O pins which are used for high voltage parallel programming. 

![J2 terminal](https://raw.githubusercontent.com/wiki/dilshan/avr-hv2/images/hv2-terminal2.svg)

- **VCC / AVCC** : +5V supply voltage. Attach all _VCC_ and _AVCC_ terminals of MCU into this pin.
- **RDY / BSY** : Notify device busy status.
- **OE** : Output enable (Active low).
- **WR** : Write pulse (Active low).
- **BS1** : Byte select 1.
- **BS2** : Byte select 2.
- **PAGEL** : Flash memory and EEPROM data page load.
- **XA1** : XTAL Action Bit 1
- **XA0** : XTAL Action Bit 0
- **XTAL1** : Clock input.
- **RESET** : +12V programming supply voltage.
- ***GND** : Ground.

For example, to program the ATmega32 externally, the wiring arrangement from _J1_ and _J2_ terminals must be similar to this:

**Wiring layout:**

![HV2 wiring layout](https://raw.githubusercontent.com/wiki/dilshan/avr-hv2/images/hv2-wiring_schem.jpg)

**Breadboard view:**

![HV2 breadboard layout](https://raw.githubusercontent.com/wiki/dilshan/avr-hv2/images/hv2-wiring_bb2.jpg)

The wiring layout is different for each microcontroller. For more details refer "_Memory Programming_" or "_Parallel Programming_" sections of the MCU datasheet.

**Warning:** Never use _J1_ and _J2_ terminals to program or read MCUs in-circuit. This programmer applies a high voltage to program the MCUs, and in-circuit programming may damage the circuit board or programmer. 