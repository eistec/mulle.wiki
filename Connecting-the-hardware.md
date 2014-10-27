## Connecting the Mulle

The Mulle should be placed in the Mulle expansion socket on the programming board. The ends of the connector is marked with the pin numbers on both the Mulle and the programmer board. If the Mulle is inserted the wrong way the pinout is designed so that the reset signal will be kept asserted on the Mulle to avoid accidental shorts.

### Power over USB

Connect a jumper over the pins VUSB and VCHR near the USB connector on the programmer board, as shown below:

![VUSB jumper position](https://raw.githubusercontent.com/eistec/mulle/develop/wiki-images/programmer-board-vusb-vchr.jpg)

If the jumper is correctly placed, a yellow led in the top middle part of the board will be lit.