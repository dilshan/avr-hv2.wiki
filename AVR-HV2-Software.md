AVR-HV2 Software can be used to read, write MCU memories, change configuration bits, and read calibration bytes. It is designed with GUI and works on Linux operating systems. The latest AVR-HV2 binaries are available to download at the release section of the GitHub repository.

To avoid permission issues, in the Linux platform, make sure to execute this software with superuser privileges. 

![AVR-HV2 software](https://raw.githubusercontent.com/wiki/dilshan/avr-hv2/images/avr-hv2-software.jpg)

## Connect and disconnect the programmer

Before connecting with the programmer specify the COM port path into the "_Device Path_" text box. 

In Linux operating systems the COM port path can be obtained using the following command:

`dmesg | grep tty`

In most of the systems path should appear similar to the following format:

      [10636.887671] cdc_acm 3-6:1.0: ttyACM0: USB ACM device

When specifying the device path make sure to insert the full device path as follows:

`/dev/ttyACM0`

