This page explains how to set up a network locally when developing, it does not involve the Mulle Gateway device. This is the quickest way to test WSN applications locally before setting up the rest of the network.

## RPL border router

The RPL border router acts as the gateway between the Mulle network and the rest of the internet.

First build and load the rpl-border-router example:

    $ cd path/to/contiki-mulle/examples/ipv6/rpl-border-router
    $ make TARGET=mulle savetarget
    $ make
    $ make flash

### Local configuration

Next we need to build a program that can set up the point to point device on the Linux side and communicate with the border router using the SLIP protocol

    $ cd path/to/contiki-mulle/tools
    $ make tunslip6

Start the program using `sudo` since we need to modify routing tables and create new virtual network devices.

    $ sudo ./tunslip6 -t tun1 -B 115200 -s /dev/ttyUSB0 fdfd::ff/64

The ttyUSB0 device number might change depending on other USB devices connected at the same time.

### Testing connectivity

If everything is working correctly it should be possible to ping both the computer and the border router.

Ping the local interface:

    $ ping6 fdfd::ff

After a few seconds, press ctrl+c to exit. If there are no replies then the tunslip6 application is not working properly.

Ping the border router:

    $ ping6 fdfd::1

The  border router application is built with hard-coded address `fdfd::1`. For normal applications (sensor nodes), each Mulle has its own unique address, the address is printed to the serial port during start up, but it may also be seen from the border router's web interface.

### List of connected wireless nodes

It should be possible to access the border router using a web browser, type

    http://[fdfd::1]

into the address field, note the brackets used to indicate IPv6 addresses in URLs, it is necessary in order to prevent the web browser from misinterpreting the `:1` as a port number.

The RPL border router will show all detected wireless nodes on the page:

    Neighbors
     fe80::454e:4628:1340:3700
    Routes
     fdfd::454e:4628:1340:3700/128 (via fe80::454e:4628:1340:3700) 16711329s

### Status LEDs

The border router application uses the LEDs to signal status. The red LED will toggle every time a radio frame is received. The green LED will toggle on every TX frame.