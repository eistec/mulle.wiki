This page gives a short description for connecting a Mulle to the programmer board. For further information about the programmer board, see [[Mulle programmer board]].

## Overview

![Programmer v0.70 description](https://raw.githubusercontent.com/eistec/mulle/develop/wiki-images/Programmer-v0.70-description.png)
([Click here for a PDF of the above image](http://www.eistec.se/downloads/Programmer-v0.70-description.pdf))

The Mulle should be placed in the Mulle expansion socket on the programming board. The ends of the connector is marked with the pin numbers on both the Mulle and the programmer board. If the Mulle is inserted the wrong way the pinout is designed so that the reset signal will be kept asserted on the Mulle to avoid accidental shorts.

## Prerequisites

* USB cable
* OpenOCD v0.7.0 or later, configured with (at least) `--enable-ftdi`
* GDB for the correct platform (`arm-none-eabi` for Mulle), or a multitarget GDB (`--enable-targets=all`)

(The programmer has been tested with openocd-0.7.0 and gdb-7.7, both arm-none-eabi and multitarget, the versions in the standard Ubuntu 14.04 software repositories are fine)

## Powering over USB

Connect a jumper over the pins VUSB and VCHR in JP7 near the USB connector on the programmer board, as shown below:

![VUSB jumper position](https://raw.githubusercontent.com/eistec/mulle/develop/wiki-images/programmer-board-vusb-vchr.jpg)

If the jumper is correctly placed, a yellow led in the top middle part of the board will be lit.

## Usage

Quick outline:

1. Start OpenOCD
2. Use GDB to connect to the OpenOCD server
3. Load the binary via GDB's `load` command
4. Run/debug/whatever using GDB

