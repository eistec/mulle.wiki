## Summary

The Mulle programmer board provides pin headers for all pins on the expansion port, as well as an on board JTAG programmer for flashing the Mulle.

## Prerequisites

* USB cable
* OpenOCD v0.7.0 or later, configured with (at least) `--enable-ftdi`
* GDB for the correct platform (`arm-none-eabi` for Mulle), or a multitarget GDB (`--enable-targets=all`)

(The programmer has been tested with openocd-0.7.0 and gdb-7.7 multitarget)

## Usage

### Using the programmer board for programming a Mulle using the Mulle expansion port connector

### Using the programmer board for programming an external device using the Cortex Debug connector

