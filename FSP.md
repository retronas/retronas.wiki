# FSP

## About

FSP is the "File Service Protocol". It is an extremely lightweight UDP based file sharing protocol, particularly suited to low memory or latency sensitive clients.

The protocol/service project is hosted here:
* http://fsp.sourceforge.net/

Swiss is the "Swiss Army Knife of GameCube Homebrew", written by Extrems and emukidid.  You can find the project here:
* https://github.com/emukidid/swiss-gc

Swiss allows booting of GameCube ISO images via FSP using a Nintendo GameCube Broadband Adaptor.

## Required hardware and software:

For this to work, you will need a Nintendo Gamecube, configured to be able to boot Swiss. For more information (including how to boot Swiss), please see the Swiss project page:
* https://github.com/emukidid/swiss-gc

You will need a Nintendo GameCube Broadband Adapter (the Ethernet version, product number DOL-015). The Nintendo GameCube Modem Adapter (phone/dial-up, product number DOL-12) will not work.  For more information on that device, see this page:
* https://www.gc-forever.com/wiki/index.php?title=Broadband_Adapter

Swiss sees frequent updates from its authors, with constant improvements to features and game compatibility.  Always ensure you are running the latest release to ensure all features work, and that you have the most recent fixes to all parts of Swiss, including the most recent fixes for FSP support as well as general game compatibility. 

You will need to place ISO images (other image types won't work) into your [[Generic ROMs folder]] under the location `roms/nintendo/gamecube/iso`.  A top level directory named `gamecube/swiss/games` also exists as a symlink back to the [[Generic ROMs folder]], and can be used as well. You can place games here from a computer via protocols such as [[Samba]], [[Netatalk]], [[FTP]], etc.

Optionally, you can buy a third party device that plugs into your memory card slot, and allows you to plug in an SD card storage device (or MicroSD within a MicroSD-to-SD converter).  Format this as FAT32, and it can be used to store settings for Swiss and remember settings after power off.

Similarly you can purchase an SD2SP2 device, which allows a MicroSD card to plug in to your Serial Port 2 on the underside of your GameCube.  Likewise, this can be used to store Swiss configuration data after power off.

It is recommended to invest in one of these SD card options, as having your 

## Installation

Run `sudo /opt/retronas/retronas.sh`, navigate to "Install things..." and choose "37 Nintendo GameCube + Swiss FSP server".

Take note of your RetroNAS IP address.  You will need it later.

This install compiles the FSP daemon (service) from source code, and can take a few minutes on older hardware or a Raspberry Pi.

## Usage

### General hardware

Ensure your Broadband Adapter (DOL-015) is plugged in to the GameCube's Serial Port 1, and you have connected an Ethernet cable to your household network.

You will need a DHCP server on your network to provide an IP address to the GameCube.  RetroNAS does not yet provide this functionality (it is planned for the future), however most household Internet gateways/routers include a DHCP server for your local computers and phones to obtain an internal IP address and share Internet access.

### Inside Swiss

This documentation is accurate to Swiss 0.6 / r1243, and may change in future versions of Swiss.

Boot Swiss, and by default it will display the contents of either "dvd:/" if you don't have an SD card installed, or "sda:/" if you do have a FAT32 formatted SD card installed.

Press the B (red) button on your controller, and then select the gear icon at the bottom of the screen.

Navigate to "Network Settings (2/5)" and set "Init network at startup" to "Yes".

Note, we are setting up "FSP" here, NOT "FTP" or "SMB". Those other two protocols cannot be used for game booting, only file management.

On the same page, scroll to "FSP Host IP" and set this to the IP address of your RetroNAS.

On the same page, scroll to "FSP Port" and set this to `2121`.

Navigate to "Save & Exit" and select with A (green button).  Note that if you don't have an SD card installed, you may get an error that the config could not be saved, however it will apply to the running Swiss instance.



