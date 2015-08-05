Some reminders from one installation

## SixXS

aiccu needs to have a valid system clock. Devices without RTC battery: run ntpdate before aiccu at boot.

## Ubuntu 15.04 (systemd)

Disable the built-in ifup ntpdate call to avoid double corrections (a race condition between NetworkManager 'up' dispatch to systemd and traditional Debian ifup.d scripts)

Add the following line to /etc/default/ntpdate:

```
exit 0
```

This makes /usr/sbin/ntpdate-debian exit without doing anything.