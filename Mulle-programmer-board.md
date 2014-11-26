The Mulle programmer board provides pin headers for all pins on the expansion port, as well as an on board JTAG programmer for flashing the Mulle.

## Overview

![Programmer v0.70 description](https://raw.githubusercontent.com/eistec/mulle/develop/wiki-images/Programmer-v0.70-description.png)
([Click here for a PDF of the above image](http://www.eistec.se/downloads/Programmer-v0.70-description.pdf))

The programmer board consists of a Mulle socket, a USB port, a UART+JTAG USB interface chip, a reset button, three status LEDs and a number of pin headers.

The USB port is used to provide power to the Mulle as well as a JTAG interface for the developer.

### LEDs

The LEDs indicate the following:

 - LED1: USB +5V is available as VUSB
 - LED2: Hardware reset on the Mulle is currently being asserted.
 - LED3: Mulle VBAT is powered.

### Jumpers

The jumpers JP7, JP8 near the top of the board are used for connecting the Mulle to the USB interface.

 - JP7: Connect a jumper between VUSB and VCHR to provide VCHR to the Mulle. 

The 

## Prerequisites

* USB cable
* OpenOCD v0.7.0 or later, configured with (at least) `--enable-ftdi`
* GDB for the correct platform (`arm-none-eabi` for Mulle), or a multitarget GDB (`--enable-targets=all`)

(The programmer has been tested with openocd-0.7.0 and gdb-7.7, both arm-none-eabi and multitarget)

## Usage

Quick outline:

1. Start OpenOCD
2. Use GDB to connect to the OpenOCD server
3. Load the binary via GDB's `load` command
4. Run/debug/whatever using GDB

### Powering the JTAG interface

The JTAG interface on the Programmer board takes its power from the Programmer board's own 3.3V power supply, which in turn is powered from the VCHR supply. VCHR should not exceed 5.5V, both for the Mulle and for the programmer board, but anything from 3.6V and up is OK.

The most straightforward way to power the programmer is by placing a jumper between the VUSB and VCHR pins close to the USB connector. VUSB is normally around 5V when powered from a computer and can provide up to 500mA of current.

### Using the programmer board for programming a Mulle using the Mulle expansion port connector


### Using the programmer board for programming an external device using the Cortex Debug connector

