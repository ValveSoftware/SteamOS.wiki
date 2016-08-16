<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  *generated with [DocToc](https://github.com/thlorenz/doctoc)*

- [About](#about)
  - [Wired](#wired)
- [References](#references)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

[Back to parent page](https://github.com/ValveSoftware/SteamOS/wiki/Hardware-Wiki)

# About
SteamOS has drivers for different gamepads out of the box. You usually don't need to do anything special other than plugging it in, and then configuring the gamepad in Steam's setting.

## Wired

|   Device  |     OS ver.      |   Steam Link?   |  link   | Tested on | Compat. Lvl |
|-----------|------------------|-----------------|---------|-----------|-------------|
|Logitech F310 wired gamepad|unknown|unknown|link|unknown|unknown|
|Sony Dualshock 3 (wired)|2.0u1:2.49|yes|[link]([https://github.com/ValveSoftware/steamos_kernel/blob/1046cf2298d8ebd6a25a80bcb69cd641d2dd8313/drivers/input/joystick/xpad.c)|20151110|partial[<sup>1</sup>](#cite1)|
|Steam Controller|unknown|unknown|[link](https://github.com/ValveSoftware/SteamOS/wiki/Valve-Steam-Controllers)|unknown|full|
|XBox One controller (wired)|unknown|unknown|[link](https://github.com/ValveSoftware/SteamOS/wiki/Microsoft-Xbox-One-Controllers)|unknown|unknown|
|Xbox 360 controller (wired)|2.0u1:2.49|yes|[link](https://github.com/ValveSoftware/SteamOS/wiki/Microsoft-Xbox-360-Controllers)|2015110|full|


# References
1. <a name="cite1"></a>Users often report default button mappings in BPM are "off," and there is not currently a way in the latest client to reconfigure them.