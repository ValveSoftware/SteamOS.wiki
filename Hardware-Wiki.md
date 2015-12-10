<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  *generated with [DocToc](https://github.com/thlorenz/doctoc)*

- [Table of contents](#table-of-contents)
- [Important: Please read](#important-please-read)
- [About](#about)
- [Resources for hardware and driver reference](#resources-for-hardware-and-driver-reference)
- [Adding hardware to this page](#adding-hardware-to-this-page)
  - [Understanding the table structure](#understanding-the-table-structure)
  - [Adding footnotes/citations](#adding-footnotescitations)
- [Flagging hardware "out of date"](#flagging-hardware-out-of-date)
  - [Shorthand legend](#shorthand-legend)
- [Hardware List](#hardware-list)
  - [Controllers](#controllers)
  - [CPUs](#cpus)
  - [GPUs](#gpus)
  - [Headsets](#headsets)
  - [Keyboards](#keyboards)
  - [Mice](#mice)
  - [Media remotes](#media-remotes)
  - [Motherboards](#motherboards)
  - [Networking hardware](#networking-hardware)
  - [Various peripherals](#various-peripherals)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

# Table of contents
* [Important: Please read](#important-please-read)
* [About](#about)
* [Resources for hardware and driver reference](#resources-for-hardware-and-driver-reference)
* [Adding hardware to this page](#adding-hardware-to-this-page)
  * [Understanding the table structure](#understanding-the-table-structure)
  * [Adding footnotes/citations](#adding-footnotescitations)
  * [Shorthand legend](#shorthand-legend)
* [Hardware list](#hardware-list)
  * [Bluetooth Devices](#bluetooth-devices)
  * [CPUs](#cpus)
  * [GPUs](#gpus)
  * [Motherboards](#motherboards)
  * [Networking hardware](#networking-hardware)
  * [USB Devices](#usb-devices)
  * [Various Peripherals](#various-peripherals)

# Important: Please read

_Please_ try to first reference Valve's [Official FAQ](http://steamcommunity.com/groups/steamuniverse/discussions/1/648814395741989999/) and [SteamOS DIY](store.steampowered.com/steamos/buildyourown) pages before searching this page, reporting issues, or otherwise calling for help.

# About
This page will serve to provide community help with identifying compatible hardware for the latest version of SteamOS, and offering assistance and knowledge for hardware that does not appear to work "out of the box." If your hardware does not work correctly, please do create an [issues ticket](https://github.com/ValveSoftware/SteamOS/issues) with detailed system information, including, but not limited to:
* A [GitHub Gist](https://gist.github.com/) with the output of `lscpi -v` (See the [How-To](https://github.com/ValveSoftware/SteamOS/wiki/How-To) pages for enabling the Linux desktop)
* Basic system information
  * Steam version information for Settings > System in SteamOS)
  * System hardware
  * Output of `lsb_release -a`
* Steps to reproduce your issue

# Resources for hardware and driver reference
* [Debian GNU/Linux HCL check](http://kmuto.jp/debian/hcl/)
* [Linux-Drivers](http://www.linux-drivers.org/)
* [Identifying drivers from the Linux kernel [advanced]](http://www.cyberciti.biz/faq/howto-display-list-of-modules-or-device-drivers-in-the-linux-kernel/)
* [Assessing your system](https://github.com/ValveSoftware/SteamOS/wiki/Getting-Started#assessing-your-system-for-compatibility)

# Adding hardware to this page

Please use the below table structure at the top of the page when adding hardware to a category page (such as Headsets). Be sure to include the correct number of "pipes" (aka "|") to create the row. The below example should be fine, but is subject to change. For the link column, it may be good to create and link a wiki page for the device if it involves a lot of information. If you wish to include more than one link, please use "Link1,Link2" as a format. Client/OS information can be obtained from Settings > System. If you do not wish to to note a column, please write "N/A" or "Unknown."

_If a particular hardware does not work_, you can flag it "out of date," (seen below) and check who made the change previously in the revisions link the top of any wiki page. Hardware that does not work should always be reported, in full, to the [issues](https://github.com/ValveSoftware/SteamOS/issues) page, with information noted in the above about section. Please try to include a change message at the bottom of the screen when adding new hardware, such as "Added Gigabyte GA-Z97N-WIFI."

There is **always** a need to catalogue setups/hardware, so if you have a working combination, feel free to send it to ProfessorKaos64, via the [contact form](http://www.libregeek.org/contact-libregeek/) at Libregeek. Use the subject header / regarding selection "SteamOS wiki" Please include the following:

* Motherboard
* CPU
* HDD
* GPU
* RAM

## Understanding the table structure

_General categories_, such as keyboards, and controllers, should be added as a _separate wiki page_ (if they do not already exist) to avoid creating a TL:DR mess. The table below is merely an _example_ of one. Most pages have tables already, so please try to use them as they are. Name new wiki pages in the format of "Hardware Wiki: NAME". The _Compat. Lvl_ stands for "Compatibility level," and should follow:

* None (not common, but can be included to signal "avoid buying."
* Partial (basic functions work needed for use in SteamOS)
* Full (All basic functions work, available hotkeys work)

**Note:**  
Please _do not_ confuse compatibility with SteamOS with the compatibility in-game. If you wish to make notes about in-game issues, create a wiki page (as noted above in the first paragraph) for the device. 

|   Device  |     OS ver.      |   Steam Link?   |  link   | Tested on | Compat. Lvl |
|-----------|------------------|-----------------|---------|-----------|-------------|
| Device   | text     | yes/no    | [Link](http://google.com) | text| text[<sup>1</sup>](#cite1)| |

## Adding footnotes/citations
If you wish to add a footnote/citation (useful for quick notes when a wiki page is not needed), use this code to add the note/link. I ask that you add it to the available "References" section at the bottom of the page, or create it, if it does not exist.

Create the superscript link:
```
[<sup>1</sup>](#cite1)
```

Linking it in the "References section"
```
1. <a name="cite1">My comment / [hyperlink](https://www.google.com)</a>
```

# Flagging hardware "out of date"
If you run across hardware that no longer works, or is "out of date" in its information, please place two tildas around the Compat. Lvl, such as "~~Partial~~ (old)".

## Shorthand legend
I also want to try and preserve vertical and horizontal space, so the following shorthand is used:
* `u` - update
* Tested on - date shorthand format YYYYMMDD

# Hardware List
***

## Controllers
* [Controllers (wireless)](https://github.com/ValveSoftware/SteamOS/wiki/Hardware-Wiki:-Controllers-(Bluetooth))
* [Controllers (wired)](https://github.com/ValveSoftware/SteamOS/wiki/Hardware-Wiki:-Controllers-(Wired))
* [Controllers (wireless)](https://github.com/ValveSoftware/SteamOS/wiki/Hardware-Wiki:-Controllers-(Wireless))

## CPUs
* [AMD](https://github.com/ValveSoftware/SteamOS/wiki/Hardware-Wiki:-AMD-CPU)
* Intel

## GPUs
* [AMD](https://github.com/ValveSoftware/SteamOS/wiki/Hardware-Wiki:-AMD-GPU)
* Intel
* [Nvidia](https://github.com/ValveSoftware/SteamOS/wiki/Hardware-Wiki:-Nvidia-GPU)

## Headsets
* [Headsets (bluetooth)](https://github.com/ValveSoftware/SteamOS/wiki/Hardware-Wiki:-Headsets)
* Headsets (Wired)
* Headsets (Wireless)

## Keyboards
* [Keyboards (USB)](https://github.com/ValveSoftware/SteamOS/wiki/Hardware-Wiki:-Keyboards-(USB))

## Mice

## Media remotes
* [Media Remotes (wireless)](https://github.com/ValveSoftware/SteamOS/wiki/Hardware-Wiki:-Media-Remotes-(wireless))
* [Media Remotes (infrared)](https://github.com/ValveSoftware/SteamOS/wiki/Hardware-Wiki:-Media-Remotes-(infrared))

## Motherboards
* [Gigabyte](https://github.com/ValveSoftware/SteamOS/wiki/Hardware-Wiki:-Gigabye-Motherboards)
* [MSI](https://github.com/ValveSoftware/SteamOS/wiki/Hardware-Wiki:-MSI-Motherboards)

## Networking hardware
* [Mini-PCI cards](https://github.com/ValveSoftware/SteamOS/wiki/Hardware-Wiki:-Mini-PCI-Network-Cards)
* USB adapters

## Various peripherals
* [Video Capture devices](https://github.com/ValveSoftware/SteamOS/wiki/Video-Capture-devices)
