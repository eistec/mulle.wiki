# Installing a cross toolchain
## Ubuntu
See https://launchpad.net/~terry.guo/+archive/gcc-arm-embedded

## Gentoo

`emerge crossdev`
`crossdev -t arm-none-eabi -s4`

In order to get a complete thumb2 newlib with proper softfloat support it is necessary to modify the default multilib specification of gcc. 
Place the following patch in `/etc/portage/patches/cross-arm-none-eabi/gcc/`

**TODO: Attach patch.**

# Installing OpenOCD

# Connecting the Mulle

# Building a simple LED blinker

# Running the LED blinker

# Using GDB to step through a program

# Building a more complex program (Contiki examples)

# Reading serial port debug output using minicom