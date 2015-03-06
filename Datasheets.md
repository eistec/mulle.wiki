## Mulle

### CPU

All Mulles (2014 and newer) use the Freescale Kinetis K60 family MCUs.

The first prototype batch used revision 1.4 (4N30D) MCU silicon, MK60DN256ZVLL10. This was later replaced with 2.4 (4N22D) MCU silicon in later batches, MK60DN512VLL10. Mulles with serial numbers 200-219, inclusive, are rev 1.4 parts, all others are rev 2.x. There are a few differences between 1.x and 2.x, this is important when building the code as some hardware registers have moved address, and other hardware registers have a slightly different bit sets. This is important to remember when working with the cpu drivers and core functionality, such as core clocking.

 - Data sheet: [rev 2.x](http://cache.freescale.com/files/32bit/doc/data_sheet/K60P100M100SF2V2.pdf), [rev 1.x](http://cache.freescale.com/files/32bit/doc/data_sheet/K60P100M100SF2.pdf)
 - Reference Manual: [rev 2.x](http://cache.freescale.com/files/32bit/doc/ref_manual/K60P100M100SF2V2RM.pdf), [rev 1.x](http://cache.freescale.com/files/32bit/doc/ref_manual/K60P100M100SF2RM.pdf)
 - [Differences between 1.4 and 2.x silicon](http://cache.freescale.com/files/32bit/doc/app_note/AN4445.pdf)
 - [Freescale's document collection](http://www.freescale.com/webapp/sps/site/prod_summary.jsp?code=K60_100&fpsp=1&tab=Documentation_Tab)

### On-board devices

#### Atmel AT86RF212B Low Power, 700/800/900 MHz Transceiver

 - [Data sheet](http://www.atmel.com/Images/Atmel-42002-MCU_Wireless-AT86RF212B_Datasheet.pdf)
 - [Vendor page](http://www.atmel.com/devices/AT86RF212B.aspx)

#### Micron M25P16 16Mb Serial NOR Flash Memory

 - [Data sheet](http://www.micron.com/~/media/documents/products/data-sheet/nor-flash/serial-nor/m25p/m25p16.pdf)
 - [Vendor page](http://www.micron.com/parts/nor-flash/serial-nor-flash/m25p16-vmc6g)

#### FM25L04B 4 Kb Serial F-RAM

 - [Data sheet](http://www.cypress.com/?docID=47756)
 - [Vendor page](http://www.cypress.com/?mpn=FM25L04B-G)

#### LIS3DH MEMS Accelerometer

 - [Data sheet](http://www.st.com/st-web-ui/static/active/en/resource/technical/document/datasheet/CD00274221.pdf)
 - [Errata sheet](http://www.st.com/st-web-ui/static/active/en/fragment/legal/statements/disclaimer/disclaimer_errata.pdf)
 - [Vendor page](http://www.st.com/web/catalog/sense_power/FM89/SC444/PF250725?icmp=pf250725_pron_pr_feb2014)

#### MIC9409x PMIC

 - [Data sheet](http://www.micrel.com/_PDF/mic9409x.pdf)

## Programmer board

### FTDI FT2232H Dual USB serial interface

Channel 0 is used as a UART interface, channel 1 is used for JTAG.