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

## Installation

Run `sudo /opt/retronas/retronas.sh`, navigate to "Install things..." and choose "37 Nintendo GameCube + Swiss FSP server".  

This install compiles the FSP daemon (service) from source code, and can take a few minutes on older hardware or a Raspberry Pi.

## Usage

### Inside Swiss

This documentation is accurate to Swiss 0.6 / r1243, and may change in future versions of Swiss.

Boot Swiss, 