This is a work in progress. Send questions to joakim.gebart@eistec.se.

## Ubuntu

Install Route Advertising Daemon, `radvd`

    $ sudo apt-get install radvd

Enable IPv6 forwarding between interfaces

    $ sudo sysctl -w net.ipv6.conf.all.forwarding=1

Persistent across reboots, edit `/etc/sysctl.conf`, uncomment `net.ipv6.conf.all.forwarding=1`

Edit radvd config, `/etc/radvd.conf`:

    interface eth0
    {
       ## (Send advertisement messages to other hosts)
       AdvSendAdvert on;
       ## (Fragmentation is bad(tm))
       AdvLinkMTU 1280;
       MaxRtrAdvInterval 300;
       ## (IPv6 subnet prefix we've been assigned by our PoP)
       prefix fdxx:xxxx:xxxx:xxxx::/64
       {
            AdvOnLink on;
            AdvAutonomous on;
       };
    };

Either enter your sixxs.net prefix or generate a random ULA prefix at http://www.simpledns.com/private-ipv6.aspx

RA messages will be broadcasted on the chosen interface, make sure that you are using the correct interface in `radvd.conf`.