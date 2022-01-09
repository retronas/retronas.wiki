# XBox360

## About

RetroNAS supports modded XBox 360s running a custom dash to be able to load games from an SMBv1 share.  The process to do this will not be documented here, however the following is reported to work on both Freestyle Dash and Aurora Dash.

Loading games via SMB allows for lengthening of the XBox 360's optical drive laser's lifespan, and is also a way to continue using an Xbox 360 console that has a damaged optical drive. 

## Installation

Run RetroNAS and navigate to "Install things" then "Microsoft XBox 360 SMB config".

Note your RetroNAS IP address, as you will need it later.

If this is your first time installing SMB services, ensure you've set the SMB password for the main RetroNAS user as well.  See the [[Samba]] documentation for instructions.

This will create a folder structure `xbox360/games` as an SMBv1 share called `xbox360` below your RetroNAS top level directory.  You can navigate to this via [[Samba]], [[Netatalk]], [[FTP]] or similar protocols from the top level, or connect directly to the `xbxo360` share.

Inside this share, put your extracted XBox 360 games, one game per sub-folder.  ISO images will not work, and games must be extracted. 

## Usage

You will need to download the "connectx.xex" and "connectx_patch.xexp" files ("xex" files are XBox360 executables, "xexp" are binary patches).  This is apparently part of the XBox360 devkit and cannot be distributed here, however there are several sources online that can be found via Google.

Until more testing can be done, the Console Mods Wiki has instructions on how to enable the ConnectX SMB browsing plugin for either the FreeStyle or Aurora custom dash software (only one is required for SMB access):
* https://consolemods.org/wiki/Xbox_360:ConnectX

Note that in the documentation where it says "Remote PC Name", this will either be `RETROSMB` (in all capital letters), or the IP address of your RetroNAS device.

All models of the XBox 360 feature 100 Mbit/s Ethernet, capped at 10 MB/s reads, and is recommended.

WiFi is an option too, however speeds vary by console.  Some only offer 802.11g at 54 Mbit/s theoretical (20 Mbit/s real world, or 2 MB/s).  Some offer 802.11n (around 100 Mbit/s or 10 MB/s real world).  WiFi's increased latency and fluctuations due to environmental noise make it less optimal for games that need to stream a lot of content while running, and can impact game loading times. 
