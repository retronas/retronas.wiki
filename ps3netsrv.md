# ps3netsrv

## About

ps3netsrv is an open source server designed to share files with a PlayStation 3 running either homebrew or custom firmware.

It is provided by the AldosTools team, as part of the webMANMOD homebrew addons for PlayStation 3:
* https://github.com/aldostools/webMAN-MOD/tree/master/_Projects_/ps3netsrv

Sony PlayStation 3 hardware and official firmware risks being unusable after PS3 online services shut down.  Time and date on PS3 consoles can only be set by connecting to Sony online servers (cannot be set via traditional NTP style services, nor manually as the end user can't write to the protected PS3 system.  In addition, PS3s with faulty optical drives become unusable.  ps3netsrv allows game owners to access their games via network shares even after Sony Online services have been turned off, or optical drive hardware has failed.

## Installation

Run RetroNAS and navigate to "Install things" and then "ps3netsrv".

Take note of your RetroNAS IP, as you'll need it later for the setup on your PlayStation 3. 

## Usage

### Setting up on RetroNAS side:

Under the RetroNAS top level directory, a folder called `ps3` will be created, and below it `ps3netsrv`.  Within it will be the following folder structure:
* GAMES
* PS3ISO
* PS2ISO
* PSXISO
* PSPISO
* BDISO
* DVDISO

If you have other file sharing protocols enabled on RetroNAS ([[Samba]], [[Netatalk]], [[FTP]], etc) you can browse to these folders from other computers.

Each folder must only contain the matching type of data.  i.e.:

`GAMES` can contain only PS3 games in file format (i.e.: contents extracted from games, not ISO images). 

`PS3ISO` contains only PlayStation 3 games in ISO image format.  Same for `PSPISO`, `PS2ISO` and `PSXISO` (PSX = PS1). 

`BDISO` and `DVDISO` are for Blu-ray and DVD video ISO images only. 

### PlayStation 3 side:

Your PlayStation 3 must be running tools like HEN (Homebrew Enabler) or CFW (Custom Firmware), and must have an IP address on the same network as your RetroNAS.  This guide will not detail those procedures, however many easy to follow guides exist online.

With that in place, download and install MutliMan and webMANMOD on to your PlayStation 3:
* https://store.brewology.com/ahomebrew.php?brewid=24
* https://github.com/aldostools/webMAN-MOD

You can optionally configure this in 2 ways:

Directly from your PlayStation 3:
* open MultiMan
* Navigate to Settings -> Network Servers
* Select /net_host0 from the list, enable it, and set the IP address to that of your RetroNAS, leaving the port as default.

or

Enable webmanMOD, use a computer/phone to browse to your PS3's IP address via a web browser:
* Click the "Setup" button
* Select the "Scan for content" drop down
* Tick the first "Scan for LAN games/videos" box, and put in the IP address of your RetroNAS, leaving the port as default. 

Ensure to refresh content (or configure the system to refresh content on reboot), and if you've placed the correct image types in the correct folders, games and software will appear on the PS3 ready to use directly off RetroNAS. 

## Performance

You can use WiFi, however it will be VERY slow. The PS3 shipped with an 802.11g WiFi chip with a theoretical maximum of 54 Mbit/s (~5 MB/s), although in reality speeds are about half that. Conversely its wired Ethernet port is Gigabit (1000 Mbit/s, ~100 MB/s) spec, although maximum speeds are somewhat lower in reality, they are still much faster than WiFi (and faster than the PS3 optical drive too).

Early testing suggests that PS3 games in ISO format (in the `PS3ISO` folder) perform better than extracted game files (in the `GAMES` folder).  I suspect that the PS3's very small cache combined with the way that ps3netsrv emulates a Blu-ray device means that streaming individual sectors of an ISO is a more efficient method for the very specific way ps3netsrv works.

The latest version of MultiMan and webMAN-MOD will always have the latest software PS3-side, so ensure you have these installed on your PS3.

RetroNAS installs the latest official release via the GitHub virtual URL:
* https://github.com/aldostools/webMAN-MOD/releases/latest

To update this, simply re-run "Install things" -> "ps3netsrv", and the newest available version as per that link will be downloaded, compiled and installed. 