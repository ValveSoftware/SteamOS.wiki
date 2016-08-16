<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  *generated with [DocToc](https://github.com/thlorenz/doctoc)*

- [About](#about)
- [Instructions](#instructions)
- [How to remote into the SteamOS Machine](#how-to-remote-into-the-steamos-machine)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

# About

Details how to remote login to SteamOS over ssh. If you have more than one SteamOS machine, use the computers IP address vs the hostname "steamos" or configure your DNS settings on your router appropriately. 

# Instructions

1. Set the [desktop and/or steam user passwords](https://github.com/ValveSoftware/SteamOS/wiki/Setting-steam-and-desktop-user-passwords)
2. Install the `openessh-server` package

# How to remote into the SteamOS Machine

```
ssh desktop@steamos
```