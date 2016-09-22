<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  *generated with [DocToc](https://github.com/thlorenz/doctoc)*

- [Notice](#notice)
  - [System Requirements](#system-requirements)
  - [List of System Requirements](#list-of-system-requirements)
- [Assessing your system for compatibility](#assessing-your-system-for-compatibility)
  - [CPU](#cpu)
  - [Motherbord](#motherboard)
  - [Disk Drive](#disk-drive)
  - [GPU](#gpu)
  - [Dual GPU configurations](#dual-gpu-configurations)
- [Before we begin](#before-we-begin)
- [Obtaining SteamOS](#obtaining-steamos)
  - [Official sources and releases](#official-sources-and-releases)
  - [Alternative Installers](#alternative-installers)
- [Creating a USB key](#creating-a-usb-key)
- [Installation](#installation)
    - [References](#references)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

# Notice

While this wiki is a nice resource for those looking at utilizing SteamOS, please do note that official documentation at the [SteamOS main landing page](store.steampowered.com/steamos) and [official pinned-forum posts](http://steamcommunity.com/groups/steamuniverse/discussions/1/648814395741989999/) should be referenced in addition to what you see here. It is the aim of wiki contributors here to ensure the information is as close as possible to what is stated officially.

There is now also an effort to establish a [hardware wiki](https://github.com/ValveSoftware/SteamOS/wiki/Hardware-Wiki) to help others with compatible and known hardware configurations.

## System Requirements
***
The current system requirements page at store.steampowered.com/steamos are a bit vague and out of date,[<sup>\[1\]</sup>](#cite1) but in general, they indicate the kind of hardware you would _generally_ want to have. The sections following this , contain more detailed information. The next section will contain some helpful hints on trying to ensure you have the best experience possible with SteamOS. While there is an [official FAQ](http://steamcommunity.com/groups/steamuniverse/discussions/1/648814395741989999/) for SteamOS over at the [Steam Universe](http://steamcommunity.com/groups/steamuniverse/) community group, this wiki will try to help shed light on various other topics.

Valve has placed standards in place for OEM's selling [Steam Machines](http://store.steampowered.com/hardware/#Machines) for purchase. If purchase a Steam Machine, system requirements are not something you need to worry about. However, choosing the right Steam Machine is another matter. Do I plan for upgrade ability, or size and convenience? Whether or not you build your own, or purchase a Steam Machine, SteamOS will still be at your disposal.

##List of System Requirements 

|                |                                          |
|----------------|------------------------------------------|
|**Processor**   |Intel or AMD 64-bit capable processor     |
|**Memory**      |4 GB (or more) RAM                        |
|**Hard Drive**  |200 GB or larger hard disk                |
|**Video Card**  |NVIDIA graphics card                      |
|                |AMD graphics card (RADEON 8500 and later) |
|                |Intel graphics                            |
| **Additional** |USB Port for installation                 |
|                |UEFI Firmware (recommended)               |

# Assessing your system for compatibility
***

## CPU

While the Steam Link will use an ARM processor, the DIY-approach with the SteamOS distribution is currently only supported on x86 processors. While Intel and AMD processors are the most popular in this spectrum, they are not the only manufacturers.

## Motherboard

It is not required you have a UEFI-compatible motherboard, but suggested. Ensure you do not have secure boot enabled, and CSM disabled.

## Disk Drive

You can technically specify as low as a 40 GB hard drive (despite the 200 GB minimum noted above), of which less than 10 GB will be made available as space for games. There should be no impact to the ability to update/upgrade SteamOS with a drive this small, but such a small drive will limit your options for modern games, which can be over 50 GB each. For this reason alone, it is recommended to follow the 200 GB requirement.

In the realm of speed, an SSD drive will greatly help your gaming experience, but is not required. SSHD (SSD hybrid drives) are another option that can give you a boost over a traditional fully-mechanical drive. 

The default partitioning scheme is as follows:

* 10.2 Gb - root
* 10.2 Gb - partition for the backup partition of root
* 10.2 Gb - swap
* nn Gb - home, taking up the rest rest of your drive's available space

**Regarding USB drives as install targets**:

USB drives as install targets are _not supported_. The installer is hardcoded to ignore USB drives as install targets, This is to avoid situations where some motherboards might present USB drvices in the wrong order, causing the installer to try and install over itself (i.e. if the installer is sda, and it tries to install to sda as a target).

## GPU

Experiences with older or non-supported GPUs may vary. It is best to compare the latest version of the chipset manufacturers driver available, to the details page of your manufacturer's driver. The list below is updated voluntarily,
so it should not be the single source of truth. It may also be prudent to check the Wikipedia page on the [Vulkan API](https://en.wikipedia.org/wiki/Vulkan_(API)). This contains a comprehensive list of GPU's and other details.

Please be aware that your GPU must support at least OpenGL 2.1 for SteamOS. Steam needs at least OpenGL 2.1 to render properly so that makes the Intel hardware support GMA 3000 (Gen 4) to Broadwell (Gen 8). Skylake (Gen 9) needs a newer version of mesa than is shipped in SteamOS as of this writing (see below). You can reference a chart of Intel generations on [wikipedia](https://en.wikipedia.org/wiki/List_of_Intel_graphics_processing_units).<sup> [\[4\]](#cite4)</sup> If your graphics card is not supported, SteamOS will attempt to use [mesa](http://www.mesa3d.org/) to provide [GLX](https://en.wikipedia.org/wiki/GLX) extensions.

|Vendor       | Driver        | Vulkan | stable ver.    | beta ver.    |Release notes                     |
|-------------|---------------|--------|----------------|--------------|----------------------------------|
| AMD | [amdgpu-pro](http://repo.steampowered.com/steamos/pool/non-free/a/amdgpu-pro-dkms) | Yes | 16.30.1 | 16.40.4 |[link](http://support.amd.com/en-us/kb-articles/Pages/AMDGPU-PRO-Beta-Driver-for-Vulkan-Release-Notes.aspxx)|
| AMD | [fglrx](http://repo.steampowered.com/steamos/pool/non-free/f/fglrx-driver) | No | 15.9 | 15.9|[link](http://support.amd.com/en-us/kb-articles/Pages/AMDCatalyst15-9LINReleaseNotes.aspx)|
| Intel | intel + [mesa](http://repo.steampowered.com/steamos/pool/main/m/mesa)<sup> [\[2\]](#cite2)</sup><sup>[\[3\]](#cite3)</sup>  | No | 10.6.3 |10.6.3 |[link](http://www.mesa3d.org/) |
| Nvidia | [nvidia](http://repo.steampowered.com/steamos/pool/non-free/n/nvidia-graphics-drivers) | Yes | 367.00.27 |367.00.27 |[link](https://developer.nvidia.com/vulkan-driver) | \

\* _More in-depth information can be found in the [Working with display drivers](https://github.com/ValveSoftware/SteamOS/wiki/Working-with-display-drivers#checking-your-currently-loaded-driver) wiki page_.

[DistroWatch's](http://distrowatch.com/steamos) listings are not always up to date. Pages, such as Nvidia's driver release notes, will list supported products. See alternative community spins for older GPU support (Not directly supported by Valve). The page also lists software that isn't part of the default installation (e.g. libreoffice).

Please note that SteamOS uses proprietary graphics card drivers for the major card manufacturers. For AMD users, this means you are, by default, utilizing the Catalyst driver (fglrx), or the binary userland driver, amdgpu-pro. AMD performance is still comparatively low to that of Nvidia's GPU's. However, a good experience can still be had using AMD graphics cards. Due to the open nature of SteamOS, alternative drivers can be used at the user's discretion. Newer drivers, such as amdgpu-pro and the nvidia driver, employ Vulkan API compatibility. This may level the playing field, not just between AMD and Nvidia, but also but between Linux and competing operating systems. 

For information on the Vulkan API, see the [Vulkan - the more you know](https://github.com/ValveSoftware/SteamOS/wiki/Vulkan:-the-more-you-know) wiki page

## Dual GPU configurations

Dual-GPU configurations in laptops (e.g. Nvidia Optimus), are not officially supported, nor work well in SteamOS for most users. While this may be indeed possible, it is far from ideal. This should be taken into consideration when deciding upon using SteamOS. For those utilizing older graphics cards, alternative community spins, such as Stephenson's Rocket, can provide such support for those older cards.

However, one of the SteamOS developers [noted](https://www.reddit.com/r/SteamOS/comments/1wd6e5/nvidia_optimus_and_steamos/cf0zhqk) this should indeed be possible:

>If you want to configure Optimus from a standard SteamOS install, I think the minimal steps would be:

>1. Change /etc/init.d/build-dkms to never take the NVIDIA branch, by eg. changing the 'grep NVIDIA' to 'grep NVIDIO'
>2. After that you should have a working system running from Intel graphics
>3. Install bumblebee/primus as you would on a standard Debian install
>4. Inside of Steam Big Picture, change the launch options of the games you wish to offload to 'primusrun %command%'

# Before we begin
***

* The [man store page](http://store.steampowered.com/steamos/buildyourown) lists the official zip archives that will allow either an "Automatic" or "Expert" installation routine.
* The .zip contains the latest SteamOS installer, in a UEFI & USB-only format. 
* The "Expert" installation mode will allow varying disk sizes and dual-booting. However, it will still require a UEFI-compatible motherboard installed from a USB drive.
* The alternative [SteamOSDVD ISO image](http://steamcommunity.com/groups/steamuniverse/discussions/1/648817378243644036/) will allow legacy BIOS installations.
* The .iso image is built by the same script used for the .zip archive, but supports UEFI and BIOS, installed from either USB or DVD. 
* The .iso and installer .zip are both around ~1.6 GB each.

# Obtaining SteamOS
***

##Official sources and releases

* [Main information page](http://store.steampowered.com/steamos/buildyourown)
* [Standard ZIP archive (UEFI)](http://repo.steampowered.com/download/SteamOSInstaller.zip) 
* [SteamOSDVD ISO image (BIOS legacy)](http://repo.steampowered.com/download/SteamOSDVD.iso)  

## Alternative Installers  
* [Stephenson's Rocket](http://stephensonsrocket.horse/)  
From the creator of Ye Olde SteamOSe comes this community SteamOS (respin) installer for non-Uefi systems, EFI, USB, DVD-compatible, Vbox Support, dual-boot, custom partition, Etc. 
* [VaporOS](http://vaporos.net/)  
A community respin providing many improvements on official installers (custom and image) including trim support, amd driver fixes and installs many packages from steampowered repos including ssh, htop and many more.  The latest version now installs xbmc.  This respin is based on Stephenson's Rocket/Ye Olde. 

# Creating a USB key
***
There are many methods to create a USB key, some better than others. Below are what are generally considered good methods by the community at large.

* [For Windows](https://github.com/ValveSoftware/SteamOS/wiki/Creating-USB-installation-media-in-Windows)
* [For OSX](https://github.com/ValveSoftware/SteamOS/wiki/Creating-USB-installation-media-in-OSX)
* [For Linux](https://github.com/ValveSoftware/SteamOS/wiki/Creating-USB-installation-media-in-Linux)

# Installation
***
See the [SteamOS installation HUB page](https://github.com/ValveSoftware/SteamOS/wiki/Installation).

### References
***
1. <a name="cite1"></a>[SteamOS (Wikipedia)](http://store.steampowered.com/steamos/buildyourown)
2. <a name="cite2"></a>[Mesa](https://en.wikipedia.org/wiki/Mesa_(computer_graphics)) also harbors most of the available free and open-source graphics device drivers, which is a bit misleading, since the actual device drivers are located in the kernel, and the user-space part consists of some compiler software. The mesa library is comprised of several packages. Checking the installed version of `libgl1-mesa-glx` for your current version should suffice. Otherwise, install `mesa-utils` and run `glxinfo | grep -i opengl`.
3. <a name="cite3"></a> [Mesa-diverted](https://en.wikipedia.org/wiki/GLX) You may notice 'mesa-diverted' vs 'mesa'being listed above. Several [vendors](https://packages.debian.org/search?searchon=names&keywords=glx-alternative) provide access to GLX. "alternatives" are deployed to allow a switchable method to provide GLX extensions. These extensions are used by the Mesa stack, inside the X server, to render OpenGL commands. This allows Mesa to remain a vendor-neutral implementation of the OpenGL specification.
4. <a name="cite4"></a> See this [Steam for Linux issues ticket](https://github.com/ValveSoftware/steam-for-linux/issues/3445)