# About

Information regarding update notifications on SteamOS

# What creates reboot/update notifications?

`update-notifier-common` wasbeen removed in Debian Jessie. `unattended-upgrades` now includes a simple script `/etc/kernel/postinst.d/unattended-upgrades` which touches the file. `reboot-notifier` is another small package which is compatible with the format of update-notifier-common. SteamOS makes use of `unattended-upgrades`.

Most of this handling is dictated in [unattended-upgrade](https://github.com/Jimdo/unattended-upgrades/blob/master/unattended-upgrade) itself.

# The "Restart to update SteamOS" flag won't go away!

_Do not anything in this section if you have not carefully read through the previous "Debugging SteamOS upgrade issues" entry!_

This generally occurs after some of kind of disconnect between manually resolving upgrade issues, and what Steam is aware of. This flag is determined by this line of code in `/usr/bin/steamos-update`:

```
if [ -f /var/run/reboot-required ] && [ "`pidof -s steam`" != '' ] ; then
```

So, if Steam is running and that file exists, a Steam UI flag is displayed. `/var/run/reboot-required` should be deleted after a reboot, but if it isn't then it is suggested you delete it manually. `/var/run/reboot-required.pkgs` (if present) should tell you which packages required the reboot.

# See also

* [Unattended upgrades](https://github.com/ProfessorKaos64/SteamOS-Tools/wiki/Unattended-Upgrades)