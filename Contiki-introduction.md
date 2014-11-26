This page explains how to download a Mulle version of Contiki, compile a simple demo program and run it on the Mulle.

## Prerequisites

 - Computer running Linux (Ubuntu 14.04 recommended) with a proper arm-none-eabi toolchain, see [[Installing toolchain (GCC)]].
 - Git software (`sudo apt-get install git` on Ubuntu)
 - 1x USB cable
 - 1x Mulle
 - 1x [[Mulle programmer board]]
 - Internet connection

## Downloading the source

The Contiki sources are maintained by Eistec in a Github repository, at https://github.com/eistec/contiki.

We will download the sources by cloning the Contiki git repository:

    $ git clone https://github.com/eistec/contiki.git

    Cloning into 'contiki'...
    remote: Counting objects: 82969, done.
    remote: Compressing objects: 100% (16635/16635), done.
    remote: Total 82969 (delta 59870), reused 82969 (delta 59870)
    Receiving objects: 100% (82969/82969), 59.43 MiB | 174.00 KiB/s, done.
    Resolving deltas: 100% (59870/59870), done.
    Checking connectivity... done.

You now have a complete copy of the Contiki sources, with Mulle platform additions.

In order to work with the Mulle, we need to switch to the correct branch (see any Git guides out there for more info)

    $ cd contiki
    $ git checkout -t origin/mulle-master

