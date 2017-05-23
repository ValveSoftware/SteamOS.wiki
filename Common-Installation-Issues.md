<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  *generated with [DocToc](https://github.com/thlorenz/doctoc)*

- [About](#about)
- [Issues List](#issues-list)
  - [Cannot detect CD-ROM when using USB install media](#cannot-detect-cd-rom-when-using-usb-install-media)
  - [Video card is too old](#video-card-is-too-old)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

# About

This page details some common issues and pitfalls when installing SteamOS

# Issues List

## Cannot detect CD-ROM when using USB install media

Try creating you USB install media again with the methods outlined in the [Getting Started](https://github.com/ValveSoftware/SteamOS/wiki/Getting-Started) wiki page. Aside from this you can do the following when the failure occurs:

1. Answer no to both prompts to enter the location
2. From the list, choose "execute a shell"\
3. List your devices with `blkid`
4. Mount your usb drive with `sudo mount /dev/sdX /cdrom`, where X is the letter of your USB drive
5. Type `exit` and try the detection again

## Video card is too old

**Message:**  
"Failure trying to run: chroot /target dpkg --force-overwrite --force-confold --skip-same-version --install /var/cache/apt/archives/nvidia-legacy-check_$VERSION"
* **Translation:**  
Your video card is either too old, or unsupported for the mentioned driver version. See "[Getting Started - GPU](https://github.com/ValveSoftware/SteamOS/wiki/Getting-Started#gpu)"