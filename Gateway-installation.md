Some reminders from one installation

## SixXS

Create an account at https://www.sixxs.net/home/

aiccu needs to have a valid system clock. Devices without RTC battery: run ntpdate before aiccu at boot.

## Ubuntu 15.04 (systemd)

Disable the built-in ifup ntpdate call to avoid double corrections (a race condition between NetworkManager 'up' dispatch to systemd and traditional Debian ifup.d scripts)

Insert a new line `exit 0` at the beginning of /etc/network/if-up.d/ntpdate, or delete /etc/network/if-up.d/ntpdate.

Alternatively, add the following line to /etc/default/ntpdate:
```
exit 0
```
(This makes /usr/sbin/ntpdate-debian exit without doing anything. The drawback is that the if-up.d script is buggy and seem to kill off the ntp daemon sometimes after the SixXS/aiccu tunnel comes online.)

Create proper systemd unit files for ntp and ntpdate to ensure that ntpdate succeeds before aiccu thinks it can run.

/etc/systemd/system/ntp.service:
```
[Unit]
Description=Network Time Service ntpd
After=ntpdate.service sntp.service
Conflicts=systemd-timesyncd.service

[Service]
ExecStart=/usr/sbin/ntpd -g -n
PrivateTmp=true

[Install]
WantedBy=multi-user.target
```

/etc/systemd/system/ntpdate.service:
```
[Unit]
Description=Set time via NTP using ntpdate
After=network-online.target nss-lookup.target
Before=time-sync.target ntp.service
Wants=time-sync.target
Conflicts=systemd-timesyncd.service

[Service]
Type=oneshot
ExecStart=/usr/sbin/ntpdate -b -u $SERVER
RemainAfterExit=yes

[Install]
WantedBy=multi-user.target
```

/etc/systemd/system/ntpdate.service.d/00servers.conf:
```
[Service]
Environment="SERVER=0.ubuntu.pool.ntp.org 1.ubuntu.pool.ntp.org 2.ubuntu.pool.ntp.org 3.ubuntu.pool.ntp.org ntp.ubuntu.com"
```

aiccu depends on time-sync.target which in turn depends on ntpdate.service. ntpdate.service depends on network-online.target and will be signalled from NetworkManager when the network comes online, regardless of connection type. The aiccu startup will be delayed until ntpdate has had a chance to contact the time servers.

## Docker

Install Docker:

    sudo apt-get install docker.io

Make sure version 1.5.0 or later is installed for IPv6 support and better armhf support. (Ubuntu 14.04 LTS is too old)

