This page provides instructions for using OMA LWM2M on Contiki. See also http://openmobilealliance.org/about-oma/work-program/m2m-enablers/

More information on the software status as available at http://sm-pc777.sm.ltu.se/~jens and here http://sm-pc777.sm.ltu.se/~jens/Contiki-LWM2M.pdf

### Leshan OMA LWM2M server
First, download and build the leshan server using the instructions available here: https://github.com/eclipse/leshan

Then add a configuration (more text to be added...)

### Contiki Resource Directory client
In the next step, add the RD client to your Contiki project.

When testing, your device should show up in leshan's web interface. 

However, since no LWM2M resources have been added we cannot actually access the Mulle.

### LWM2M Contiki resources
The minimal set of resources needed are...

### IPSO Smart Objects Contiki resources
The newest version of leshan supports IPSO Smart Objects. To enable the provided IPSO objects, just add the corresponding resource file in ipso_init() and register it in rd_client.c
