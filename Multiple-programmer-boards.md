When more than one programmer board is connected to the same computer, OpenOCD will simply pick one of them to connect to. To specify which board to connect to, use the `ftdi_serial` command:

    openocd -f ~/eistec/src/mulle/openocd/mulle.cfg -c 'ftdi_serial 147'

to connect to the programmer board with serial number 147. The serial number is written on a sticker in the lower left corner of the programmer board.

**Note**: It is not possible to distinguish the Mulle device by its serial number when connected via the programmer board, only the programmer boards' serial numbers themselves.

Currently, it is not possible to have more than one OpenOCD process running at the same time using the Mulle configuration file, there are errors when starting ("Address already in use" or similar error messages indicating that the port number needs to be changed).

It can still be useful to have more than one Mulle programmer connected in order to be able to debug one of the connected boards while powering the other board. For example, running the rpl-border-router on one board and running a sensor application being debugged on another board.

TODO: Information on how to run more than one openocd process in parallel without "port already in use" errors.