*For data sheets for all components, see [[Datasheets]]*

The Mulle is a miniature wireless Embedded Internet System (EIS) suitable for wireless sensors connected to the Internet of Things, and designed for rapid prototyping.

See also: http://www.eistec.se/mulle/wsn

### CPU

All Mulles (2014 and newer) use the Freescale Kinetis K60 family MCUs.

The first prototype batch used revision 1.4 (4N30D) MCU silicon, MK60DN256ZVLL10. This was later replaced with 2.4 (4N22D) MCU silicon in later batches, MK60DN512VLL10. Mulles with serial numbers 200-219, inclusive, are rev 1.4 parts, all others are rev 2.x. There are a few differences between 1.x and 2.x, this is important when building the code as some hardware registers have moved address, and other hardware registers have a slightly different bit sets. This is important to remember when working with the cpu drivers and core functionality, such as core clocking.

### On-board devices

#### Atmel AT86RF212B Low Power, 700/800/900 MHz Transceiver

The AT86RF212 that was used in the legacy Mulle v6.2 has been replaced with a newer revision, AT86RF212B.

Connection:
 - SPI bus 0, (CPOL=0, CPHA=0)
 - Chip select active low, SPI0_PCS1 (PTD4)

#### Micron M25P16 16Mb Serial NOR Flash Memory

This memory is used for Contiki's CFS file system, for storing configuration and measurement files.

Connection:
 - SPI bus 0, (CPOL=1, CPHA=1) or (CPOL=0, CPHA=0)
 - Chip select active low, SPI0_PCS2 (PTD5)

#### FM25L04B 4 Kb Serial F-RAM

This smaller memory is more resilient to multiple writes and is used for storing counters and other data that is updated more frequently, in order to save on the flash memory erase cycles.

Connection:
 - SPI bus 0, (CPOL=1, CPHA=1) or (CPOL=0, CPHA=0)
 - Chip select active low, SPI0_PCS3 (PTD6)

#### LIS3DH MEMS Accelerometer

This is a basic 3-axis MEMS accelerometer sensor. It also has a built in temperature sensor which can be used to measure temperature, however the scale and resolution of the temperature readings is somewhat unclear, it may be better to use a dedicated temperature sensor if that is the main application.

Connection:
 - SPI bus 0, (CPOL=1, CPHA=1)
 - Chip select active low, SPI0_PCS0 (PTD0)
