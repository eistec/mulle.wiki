This page explains how to set up a network locally when developing, it does not involve the Mulle Gateway device. This is the quickest way to test WSN applications locally before setting up the rest of the network.

## RPL border router

The RPL border router acts as the gateway between the Mulle network and the rest of the internet.

First build and load the rpl-border-router example:

    export PROGRAMMER_SERIAL=123
    export MULLE_SERIAL=234
    cd path/to/contiki-mulle/examples/ipv6/rpl-border-router
    make clean
    make TARGET=mulle savetarget
    make
    make flash

If you need to restart the Mulle, issue the following command:

    make reset

### Local configuration

Next we need to build a program that can set up the point to point device on the Linux side and communicate with the border router using the SLIP protocol

    cd path/to/contiki-mulle/tools
    make tunslip6

Start the program using `sudo` since we need to modify routing tables and create new virtual network devices.

    sudo ./tunslip6 -t tun1 -B 115200 -s /dev/ttyUSB0 fdfd::ff/64

The ttyUSB0 device number might change depending on other USB devices connected at the same time.

### Testing connectivity

If everything is working correctly it should be possible to ping both the computer and the border router.

Ping the local interface:

    ping6 fdfd::ff

After a few seconds, press ctrl+c to exit. If there are no replies then the tunslip6 application is not working properly.

Ping the border router:

    ping6 fdfd::1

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

To ping a wireless Mulle, do:

    ping6 fdfd::454e:4628:1340:3700

### Status LEDs

The border router application uses the LEDs to signal status. The red LED will toggle every time a radio frame is received. The green LED will toggle on every TX frame.

## An example wireless client application

An example of a wireless node application can be found in the `examples/er-rest-example` directory within the Contiki sources.

    export PROGRAMMER_SERIAL=123
    export MULLE_SERIAL=234
    cd path/to/contiki-mulle/examples/er-rest-example
    make TARGET=mulle savetarget
    make
    make flash FILENAME=er-example-server.mulle

Note: You possibly have two programmer boards connected at this point, make sure you are using the correct programmer serial here in order to avoid accidentally flashing over the border router Mulle we programmed earlier.

Note: The er-rest-example is a bit special in that it will built two different binaries, so we need to tell the flashing script about which file we want to use when flashing the Mulle.

### Accessing the running `er-example-server`

In Firefox, install [the Copper addon](https://addons.mozilla.org/en-US/firefox/addon/copper-270430/) (by Matthias Kovatsch)

Then, look at the border router status page at [http://[fdfd::1]/](http://[fdfd::1]/) and see if the node has connected to the network yet.
It may take up to a minute before the newly started node shows up on the status page.

Find the address of the node, it should begin with `fdfd::` (not `fe80::`)

Type `coap://[fdfd::node:address:goes:here]` into the address bar in Firefox. It should show the Copper user interface for accessing CoAP resources.

Press Discover to see which resources are available at the remote node.

### Using OMA LWM2M for Contiki on the Mulle ###

https://github.com/eistec/mulle/wiki/OMA-LWM2M

### RD Client ###
https://github.com/eistec/mulle/wiki/Resource-Directory-client