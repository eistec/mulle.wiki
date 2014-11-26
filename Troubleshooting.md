Some common problems and their solutions are collected here.

If you have a problem that is not solved here, either contact [support@eistec.se](mailto:support@eistec.se), [+46 730 65 13 83](tel:+46730651383) or, if you believe it to be a bug in the code, open an issue on the [Issue tracker](https://github.com/eistec/contiki/issues).

## Building

Problems when compiling:

### `make: arm-none-eabi-gcc: Command not found`

Missing toolchain, see [[Installing toolchain (GCC)]]

### `make: clang: Command not found`

Clang is not installed, switch to using GCC:

    unset BUILD_WITH_CLANG

or

    export BUILD_WITH_CLANG=0

or install Clang:

    sudo apt-get install clang

on Ubuntu

## Debugging/flashing

### `make: openocd: Command not found`

Missing OpenOCD, see [[Installing toolchain (GCC)]]

### Permission denied when using OpenOCD, or `Error: libusb_open() failed with -3`

Permission error, either add the user to the relevant user group (`dialout` on Ubuntu, Linux Mint, and probably other derivatives, `usb` on Gentoo).

    sudo gpasswd -a $USER dialout

After this you must log out and log in to update group assignments.

### `Error: unable to open ftdi device with vid 0403, pid 6010, description 'Mulle Programmer v0.60' and serial '*'`, `Error: no device found`

Either a permission error, see above, or wrong setting for `PROGRAMMER_SERIAL`.

Set the programmer serial number before flashing:

    export PROGRAMMER_SERIAL=123

### Problems connecting via JTAG, or  `JTAG-DP STICKY ERROR` in OpenOCD

This happens sometimes while debugging when entering low power modes. LLS mode and lower will disable the JTAG interface on the CPU and cause OpenOCD to lose connection with the CPU. The easiest way to un-stick the JTAG is to reset the device and immediately halt the CPU.

In GDB:

    mon reset halt

Will tell OpenOCD to perform a hardware reset and immediately halt execution after releasing the reset signal.
