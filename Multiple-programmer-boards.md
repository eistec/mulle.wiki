When more than one programmer board is connected to the same computer, OpenOCD will simply pick one of them to connect to. To specify which board to connect to, use the `ftdi_serial` command:

    openocd -f ~/eistec/src/mulle/openocd/mulle.cfg -c 'ftdi_serial 147'

to connect to the programmer board with serial number 147. The serial number is written on a sticker in the lower left corner of the programmer board.

**Note**: It is not possible to distinguish the Mulle device by its serial number when connected via the programmer board, only the programmer boards' serial numbers themselves.