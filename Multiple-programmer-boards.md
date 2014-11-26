When more than one programmer board is connected to the same computer, OpenOCD will simply pick one of them to connect to. To specify which board to connect to, use the `ftdi_serial` command:

    openocd -f ~/eistec/src/mulle/openocd/mulle.cfg -c 'ftdi_serial 147'

to connect to the programmer board with serial number 147. The serial number is written on a sticker in the lower left corner of the programmer board.

**Note**: It is not possible to distinguish the Mulle device by its serial number when connected via the programmer board, only the programmer boards' serial numbers themselves.

In order to run multiple OpenOCD instances simultaneously, you must change the port(s) that openocd is using, otherwise errors such as "Address already in use" or similar messages will appear when starting OpenOCD indicating that the port number needs to be changed.

To change the port, if running OpenOCD from the Contiki `make` system: set the GDB_PORT environment variable to a unique number in the interval 1024 <= GDB_PORT <= 65535.
if running OpenOCD manually from the command line: add `-c 'tcl_port 0' -c 'telnet_port 0' -c 'gdb_port $GDB_PORT'` to the command line. Replace `$GDB_PORT` with a unique port number.

Note that it is not necessary to keep an `openocd` process running in order to use the UART. For example, running the rpl-border-router on one board and running a sensor application being debugged on another board.