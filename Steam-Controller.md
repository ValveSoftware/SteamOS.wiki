<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  *generated with [DocToc](https://github.com/thlorenz/doctoc)*

- [About](#about)
- [Testing input](#testing-input)
- [Determining device specfics](#determining-device-specfics)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

# About

This wiki page is a stub. Please consider expanding it.

# Testing input

You can use some tools available to you, such as `evtest` (See: [Arch Linux wiki](https://wiki.archlinux.org/index.php/Gamepad#Testing_Your_Configuration)) to monitor input events.

# Determining device specfics

You can run `lsusb -v` and find the section mentioning "Steam Controller". A dump of an example command is [here](https://gist.github.com/ProfessorKaos64/5d19bc61d93ea3a41192d483b13ee37b)

```
  idVendor           0x28de 
  idProduct          0x1142 
```

You can use an [online hex to decimal](http://www.binaryhexconverter.com/hex-to-decimal-converter) calculator to get the expected value for controller configuration utilities.