# Installing a cross toolchain
## Ubuntu
See https://launchpad.net/~terry.guo/+archive/gcc-arm-embedded

This should be all that is needed for a cross toolchain (untested):

    sudo add-apt-repository ppa:terry.guo/gcc-arm-embedded
    sudo apt-get update
    sudo apt-get install gcc-arm-none-eabi

## Gentoo

    emerge crossdev
    crossdev -t arm-none-eabi -s4

In order to get a complete thumb2 newlib with proper softfloat support it is necessary to modify the default multilib specification of gcc. 
Place the following patch in `/etc/portage/patches/cross-arm-none-eabi/gcc/`

https://raw.githubusercontent.com/eistec/mulle/develop/toolchain/arm-none-eabi-gcc-cortex-multilib.patch

# Installing OpenOCD

## Ubuntu

OpenOCD is available in the Ubuntu repositories. Open a terminal and type:

    sudo apt-get install openocd

## Gentoo

OpenOCD is available in the Gentoo repositories as `dev-embedded/openocd`, it is only available in the unstable arch. Add `dev-embedded/openocd` to `package.keywords` and make sure the `ftdi` USE flag is enabled.

    mkdir -p /etc/portage/package.keywords
    mkdir -p /etc/portage/package.use
    echo "dev-embedded/openocd" >> /etc/portage/package.keywords/openocd
    echo "dev-embedded/openocd ftdi" >> /etc/portage/package.use/openocd
    emerge -av openocd

# Installing GDB

## Ubuntu

Install arm-none-eabi-gdb from the cross toolchain PPA (Follow the instructions above)

    sudo apt-get install gdb-arm-none-eabi

## Gentoo

Either build a multitarget gdb binary with `USE=multitarget` or install arm-none-eabi-gdb using crossdev

    [follow the instructions above to build a cross toolchain]
    emerge -av cross-arm-none-eabi/gdb

# Connecting the Mulle

The Mulle should be placed in the Mulle expansion socket on the programming board. The ends of the connector is marked with the pin numbers on both the Mulle and the programmer board. If the Mulle is inserted the wrong way the pinout is designed so that the reset signal will be kept asserted on the Mulle to avoid accidental shorts.

## Power through USB

Connect a jumper over the pins VUSB and VCHR near the USB connector on the programmer board, as shown below:

![VUSB jumper position](https://raw.githubusercontent.com/eistec/mulle/develop/wiki-images/programmer-board-vusb-vchr.jpg)

# Using the Mulle files

The Github repository contains configuration files for OpenOCD and GDB as well as code examples for getting up and running with Mulle development.

Download the files to the local machine using Git:

    git clone https://github.com/eistec/mulle.git

# Building a simple LED blinker

A simple test program is found in `mulle/minimal/leds/`

*TODO: Makefile and instructions*

# Running the LED blinker

WIP, just some quick reminders

In a terminal:

    openocd -f path/to/mulle/openocd/mulle.cfg

In another terminal:

    arm-none-eabi-gdb -x path/to/mulle/gdb/mulle-arch.gdb my-program.mulle

To connect to OpenOCD from the GDB command prompt:

    tar ext :3333

In a third terminal:

    minicom -D /dev/ttyUSB0

To get proper newlines in minicom, press `ctrl+a` followed by `w`, then `ctrl+a` `u`.

In the GDB window:

* `load` - loads the program binary into the Mulle CPU flash.
* `c` - continue the program execution
* `bt` - print a backtrace.
* `ctrl+c` (when running) - stop program execution.
* `mon help` - list all OpenOCD-specific commands.
* `mon [command]` - send [command] to OpenOCD. See OpenOCD manual for further information.

See also: http://www.stanford.edu/class/cs107/other/gdbrefcard.pdf

# Using GDB to step through a program

# Building a more complex program (Contiki examples)

The Mulle platform is not (yet!, 2014-06-10) part of the official Contiki distribution, therefore we need to download Eistec's own Mulle fork of Contiki. The Eistec repository is located at https://github.com/eistec/contiki

## Downloading the Contiki sources

First, download the sources:

    git clone https://github.com/eistec/contiki contiki-mulle

Check out the correct branch locally, this should be performed the first time cloning the repository.

    cd mulle-contiki
    git branch -t mulle-2-7 origin/mulle-2-7
    git checkout mulle-2-7

the clone might already have a copy of the correct branch, the following error can be safely ignored:

    fatal: A branch named 'mulle-2-7' already exists.

## Building the example

We will build a simple example that polls the accelerometer on the Mulle board and prints the raw values to the serial port terminal.

First, find the example code:

    cd examples/lis3dh-poll

Tell the Contiki build system that we want to build for the Mulle platform:

    make TARGET=mulle savetarget

The above command will save the target as the default for the current project (directory), we will need to do the same thing in every example before we build them for the first time.

Build the code:

    make

If all has gone well, near the end we will see a summary of the size of the built binary:

           33216 bytes in ROM
            3136 bytes in RAM

## Uploading the binary to the target

Once we have a binary we need a way to copy it from our development system to the Mulle board.

Open a new terminal window and start OpenOCD for communicating with the Mulle programmer board:

    openocd -f path/to/mulle/openocd/mulle.cfg

We have a special Makefile target in Contiki for uploading the finished binary to the Mulle:

    make upload

The Makefile will start GDB, connect to the default OpenOCD port, reset the target, and upload the binary.

After the upload is finished the target needs to be reset again, type `mon reset halt`, followed by `c`, at the GDB prompt.

# Reading serial port debug output using minicom

Minicom is a serial terminal program that can be used to view the output from the serial port (UART) on the Mulle.

First, the jumpers on the TX/RX pins must be connected in order to connect the Mulle UART pins to the Programmer board's USB chip.

_TODO: Add figure displaying which jumpers_

In order to get Minicom to behave a little better with regard to line breaks and wrapping long lines, put the following in a file named `~/.minirc.dfl`:

    pu backspace        BS
    pu rtscts           No
    pu linewrap         Yes 
    pu addcarreturn     Yes 

To start minicom, you need to specify the serial port device (usually /dev/ttyUSB0, but could different depending on number of connected serial USB adapters and the Linux kernel):

    minicom -D /dev/ttyUSB0

press `ctrl+a`, `x` to exit Minicom.