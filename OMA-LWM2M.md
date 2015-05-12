This page provides instructions for using OMA LWM2M on Contiki. See also http://openmobilealliance.org/about-oma/work-program/m2m-enablers/

More information on the software status as available at http://sm-pc777.sm.ltu.se/~jens and here http://sm-pc777.sm.ltu.se/~jens/Contiki-LWM2M.pdf

### Leshan OMA LWM2M server
First, download and build the leshan server using the instructions available here: https://github.com/eclipse/leshan

Then add a configuration (more text to be added...)

### Contiki Resource Directory client
In the next step, add the RD client to your Contiki project.

First download rd_client.c and rd_client.h and put in the project folder. Add rd_client.c to the source list in the Makefile (the example shows the rpl-border-router project)
```
PROJECT_SOURCEFILES += slip-bridge.c rd_client.c
```
Also increase the uIP send buffer and enable LWM2M in project_conf.h
```
#define UIP_CONF_BUFFER_SIZE    256
...

// enable OMA LwM2M framework
#define WITH_OMA_LWM2M  1
```

You must also add the address fdfd::ff/64 to you tun1 interface since the RD client is coded to register there (if you use another IPv6 address line, or modify the server address in rd-client.h).
```
sudo ifconfig tun1 inet6 add fdfd::ff/64
```
When testing, your device should show up in leshan's web interface. 

However, since no LWM2M resources have been added we cannot actually access the Mulle.

### LWM2M Contiki resources
The minimal set of resources needed are found in my github repo. Download all LWM2M resources and put them in the resources/ folder. Add oma_lwmwm[.c .h] in the project folder.

Include LWM2M in the project main file
```
#include "oma_lwm2m.h"
```

and add oma_lwm2m.c to the Makefile
```
PROJECT_SOURCEFILES += slip-bridge.c rd_client.c
```

Initialize the OMA LWM2M framework with:

```
 /* Initialize the REST engine. */
  rest_init_engine();

#if WITH_OMA_LWM2M == 1
  oma_lwm2m_init();
#endif
```

### IPSO Smart Objects Contiki resources
The newest version of leshan supports IPSO Smart Objects. To enable the provided IPSO objects, just add the corresponding resource file in ipso_init() and register it in rd_client.c
