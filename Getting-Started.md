## System Requirements
***
The current system requirements[<sup>1</sup>](#cite1) page at store.steampowered.com/steamos are a bit vague, but in general, they indicate the kind of hardware you would _generally_ want to have. The next section will contain some helpful hints on trying to ensure you have the best experience possible with SteamOS. While there is an [official FAQ](http://steamcommunity.com/groups/steamuniverse/discussions/1/648814395741989999/) for SteamOS over at the [Steam Universe](http://steamcommunity.com/groups/steamuniverse/) community group, this wiki will try to help shed light on various other topics.

######System Requirements
* Intel or AMD 64-bit capable processor
* 4 GB (or more) RAM
* 500 GB or larger hard disk
* NVIDIA (post-Fermi graphics cards),[14] Intel, or AMD graphics card (Radeon 8500 or newer)
* USB port for installation
* Optional: UEFI boot support

## Assessing your system for compatibility
***

######Graphics cards
Experiences with older or non-supported GPUs may vary. It is best to compare the version package [here](distrowatch.com/steamos), under the official release (currently Alchemist), to the details page of your manufacturers driver. Pages, such as Nvidia's drive release notes, will list supported products. See alternative community spins for older GPU support (Not directly supported by Valve).


## Before we begin
***

* The [official zip archive](store.steampowered.com/steamos) download uses clonezilla to lay down a 1 TB image on a same-size hard drive.
* The custom installer will allow varying disk sizes through it's expert installation mode, however, it will still require a EFI-compatible motherboard.
* The alternative [SteamOSDVD ISO image](repo.steampowered.com/download/) will allow legacy BIOS installations.

## Obtaining SteamOS
***

##### Official sources and releases
* [Official installers](store.steampowered.com/steamos)
* [SteamOSDVD.ISO SteamOS](http://steamcommunity.com/groups/steamuniverse/discussions/1/648817378243644036/)   Legacy installer provided by Valve providing support for BIOS machines, Dual Boot support and DVD/USB drive compatible.

##### Alternative Installers  
* [Stephenson's Rocket](http://directhex.github.io/steamos-installer/)  
Community SteamOS (respin) installer for non-Uefi systems, EFI, USB, DVD-compatible, Vbox Support, dual-boot, custom partition, Etc. 
* [VaporOS SteamOS](https://github.com/sharkwouter/steamos-installer)  
Community (respin) providing many improvements on official installers (custom and image) including trim support, amd driver fixes and installs many packages from steampowered repos including ssh, htop and many more.  The latest version now installs xbmc.  This respin is based on Stephenson's Rocket/Ye Olde. 

## Creating a USB key
***
There are many methods to create a USB key, some better than others. Below are what are generally considered good methods by the community at large.

#### For Windows
#### For OSX
#### For Linux

######Using unzip (main installers)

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

######Using dd (ISO image installations)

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

## Installation
***
See the below [installation HUB page](https://github.com/ValveSoftware/SteamOS/wiki/Installation).

### References
***
1. <a name="cite1"></a>[SteamOS (Wikipedia)](http://store.steampowered.com/steamos/buildyourown)