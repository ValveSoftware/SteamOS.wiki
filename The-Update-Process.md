<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  *generated with [DocToc](https://github.com/thlorenz/doctoc)*

- [About](#about)
- [What creates reboot/update notifications?](#what-creates-rebootupdate-notifications)
- [The "Restart to update SteamOS" flag won't go away!](#the-restart-to-update-steamos-flag-wont-go-away)
- [See also](#see-also)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

# About

Information regarding update notifications on SteamOS

# What creates reboot/update notifications?

`update-notifier-common` was removed in Debian Jessie. `unattended-upgrades` now includes a simple script `/etc/kernel/postinst.d/unattended-upgrades` which touches the file. `reboot-notifier` is another small package which is compatible with the format of update-notifier-common. SteamOS makes use of `unattended-upgrades` to update the system in a seamless fashion.

Once you login, [/usr/bin/steamos-update](https://gist.github.com/mdeguzis/5c8dff20378c04bf5bb3) fires off. This will process a few items, including the [unattended-upgrade](https://github.com/Jimdo/unattended-upgrades/blob/master/unattended-upgrade) process. After this script is complete, the "inbox" is refreshed. Any updates requiring restart of the Steam client or SteamOS will be indicated by an envelope in the top right corner of the screen.

# SteamOS boot workflow

See: [SteamOS-Boot-Process](https://github.com/ValveSoftware/SteamOS/wiki/Components-of-SteamOS#the-boot-process)

# The "Restart to update SteamOS" flag won't go away!

_Do not anything in this section if you have not carefully read through the previous "Debugging SteamOS upgrade issues" entry!_

This generally occurs after some of kind of disconnect between manually resolving upgrade issues, and what Steam is aware of. This flag is determined by this line of code in `/usr/bin/steamos-update`:

```
if [ -f /var/run/reboot-required ] && [ "`pidof -s steam`" != '' ] ; then
```

So, if Steam is running and that file exists, a Steam UI flag is displayed. `/var/run/reboot-required` should be deleted after a reboot, but if it isn't then it is suggested you delete it manually. `/var/run/reboot-required.pkgs` (if present) should tell you which packages required the reboot.

# See also

* [Unattended upgrades](https://github.com/ProfessorKaos64/SteamOS-Tools/wiki/Unattended-Upgrades)