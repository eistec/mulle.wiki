This page explains how to download a Mulle version of Contiki, compile a simple demo program and run it on the Mulle.

## Introduction

The Mulle platform is not (yet!, 2014-11-26) part of the official Contiki distribution, therefore we need to download Eistec's own Mulle fork of Contiki. The Eistec repository is located at https://github.com/eistec/contiki

## Prerequisites

 - Computer running Linux (Ubuntu 14.04 recommended) with a proper arm-none-eabi toolchain, see [[Installing toolchain (GCC)]].
 - Git software (`sudo apt-get install git` on Ubuntu)
 - 1x USB cable
 - 1x Mulle
 - 1x [[Mulle programmer board]]
 - Internet connection

## Downloading the source

The Contiki sources are maintained by Eistec in a Github repository, at https://github.com/eistec/contiki.

We will download the sources by cloning the Contiki git repository:

    $ git clone https://github.com/eistec/contiki.git

    Cloning into 'contiki'...
    remote: Counting objects: 82969, done.
    remote: Compressing objects: 100% (16635/16635), done.
    remote: Total 82969 (delta 59870), reused 82969 (delta 59870)
    Receiving objects: 100% (82969/82969), 59.43 MiB | 174.00 KiB/s, done.
    Resolving deltas: 100% (59870/59870), done.
    Checking connectivity... done.

You now have a complete copy of the Contiki sources, with Mulle platform additions.

In order to work with the Mulle, we need to switch to the correct branch (see any Git guides out there for more info)

    $ cd contiki
    $ git checkout -t origin/mulle-master
    Branch mulle-master set up to track remote branch mulle-master from origin.
    Switched to a new branch 'mulle-master'

## Building an example application

We will build a simple example that polls the accelerometer on the Mulle board and prints the raw values to the serial port terminal.

First, find the example code:

    cd examples/lis3dh-poll

Tell the Contiki build system that we want to build for the Mulle platform:

    make TARGET=mulle savetarget

The above command will save the target as the default for the current project (directory), we will need to do the same thing in every example before we build them for the first time.

Tell the Contiki build system which Mulle device you are building for (there are currently, 2014-11-26, two different hardware revisions of the Mulle board, by supplying a serial number to the build system, we can ensure that the correct version of the code will be built)

    export MULLE_SERIAL=234

Now we are ready to compile the code:

    make

If all has gone well, near the end we will see a summary of the size of the built binary:

           33216 bytes in ROM
            3136 bytes in RAM

## Uploading the binary

In order to run the program, we need to write it to the Mulle device.

First, tell the Contiki build system what programmer device to use:

    export PROGRAMMER_SERIAL=123

replace 123 with the number on the white sticker on the programmer board.

Then we can upload the binary to the board:

    make flash

## Communicating with the Mulle debug terminal

In order to see the output from your program, we need to open a terminal connection to the Mulle. This can be done using any serial terminal software, such as minicom or pyterm, or using Contiki's `serialdump` utility:

    make term PROGRAMMER_SERIAL=123

`PROGRAMMER_SERIAL=xxx` is only necessary if you have more than one programming board connected. Replace `123` with your programming board serial number to specify which board to connect to.

Remember, the jumpers on the TX/RX pins (JP8) on the programming board must be connected in order to connect the Mulle UART pins to the Programmer board's USB chip.
