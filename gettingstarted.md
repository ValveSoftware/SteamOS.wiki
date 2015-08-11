## Getting Started
***
To install SteamOS on your own, you will need:

* A compatible CD-ROM drive and/or USB drive
* A compatible hard drive compatible with the installer type you choose (See: [download page notes](store.steampowered.com/steamos/buildyourown))
* A compatible GPU
 * Note: Experiences with older or non-supported GPUs may vary. It is best to compare the version package [here](distrowatch.com/steamos), under the official release (currently Alchemist), to the details page of your manufacturers driver. Pages, such as Nvidia's drive release notes, will list supported products. See alternative community spins for older GPU support (Not directly supported by Valve).
* A network connection (for updates)

## Key installation notes
***
* The [official zip archive](store.steampowered.com/steamos) download uses clonezilla to lay down a 1 TB image on a same-size hard drive.
* The custom installer will allow varying disk sizes through it's expert installation mode, however, it will still require a EFI-compatible motherboard.
* The alternative [SteamOSDVD ISO image](repo.steampowered.com/download/) will allow legacy BIOS installations.

## Before we begin
***

* The [official zip archive](store.steampowered.com/steamos) download uses clonezilla to lay down a 1 TB image on a same-size hard drive.
* The custom installer will allow varying disk sizes through it's expert installation mode, however, it will still require a EFI-compatible motherboard.
* The alternative [SteamOSDVD ISO image](repo.steampowered.com/download/) will allow legacy BIOS installations.
## Downloading SteamOS

#### Official sources and releases
***

* [Official installers](store.steampowered.com/steamos)
* [SteamOSDVD.ISO SteamOS](http://steamcommunity.com/groups/steamuniverse/discussions/1/648817378243644036/)   Legacy installer provided by Valve providing support for BIOS machines, Dual Boot support and DVD/USB drive compatible.

#### Alternative Installers  
* [Stephenson's Rocket](http://directhex.github.io/steamos-installer/)  
Community SteamOS (respin) installer for non-Uefi systems, EFI, USB, DVD-compatible, Vbox Support, dual-boot, custom partition, Etc. 
* [VaporOS SteamOS](https://github.com/sharkwouter/steamos-installer)  
Community (respin) providing many improvements on official installers (custom and image) including trim support, amd driver fixes and installs many packages from steampowered repos including ssh, htop and many more.  The latest version now installs xbmc.  This respin is based on Stephenson's Rocket/Ye Olde. 
## Creating a USB key

There are many methods to create a USB key, some better than others. Below are what are generally considered good methods by the community at large.

#### For Windows
#### For OSX
#### For Linux

#####Using unzip (main installers)

1. Locate you usb drive (e.g. /dev/sdX)
```
lsblk
```

2. Download either the standard or custom installer from the [SteamOS download page](store.steampowered.com/steamos)
3. Locate the zip file in your GUI environment or in a terminal window.
4. unzip the contents directly to a formatted / clean FAT32-formatted USB drive, using a GUI archive utility, or a command such as below.
```
sudo unzip MyZipFile.zip -d /dev/sdX
```

#####Using dd (ISO image installations)

1. Download the installation media desired from Valve or the community installer pages
2. Open a terminal window and use the following syntax below.

Locate you usb drive (e.g. /dev/sdX)
```
lsblk
```
Create the image
```
sudo dd if=/path/to/installation/media.iso of=/dev/sdX
``` 

## Booting Onto the USB media
***

## Installation

See the below wiki pages for installation (official and non-official)

* [Official Valve documentation](http://store.steampowered.com/steamos/buildyourown)
* [GitHub Wiki documentation](https://github.com/ValveSoftware/SteamOS/wiki/Installation-Standard) - Standard installation
* [GitHub Wiki documentation](https://github.com/ValveSoftware/SteamOS/wiki/Installation-VMware) - VMware installation
* [GitHub Wiki documentation](https://github.com/ValveSoftware/SteamOS/wiki/Installation-VirtualBox) - VirtualBox installation

***

