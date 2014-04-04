## Summary

The Mulle programmer board provides pin headers for all pins on the expansion port, as well as an on board JTAG programmer for flashing the Mulle.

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

