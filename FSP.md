# FSP

## About

FSP is the "File Service Protocol". It is an extremely lightweight UDP based file sharing protocol, particularly suited to low memory or latency sensitive clients.

The protocol/service project is hosted here:
* http://fsp.sourceforge.net/

Swiss is the "Swiss Army Knife of GameCube Homebrew", written by Extrems and emukidid.  You can find the project here:
* https://github.com/emukidid/swiss-gc

Swiss allows booting of GameCube ISO images via FSP using a Nintendo GameCube Broadband Adaptor.

## Required hardware and software:

For this to work, you will need a Nintendo GameCube, configured to be able to boot Swiss. For more information (including how to boot Swiss), please see the Swiss project page:
* https://github.com/emukidid/swiss-gc

You will need a Nintendo GameCube Broadband Adapter (the Ethernet version, product number DOL-015). The Nintendo GameCube Modem Adapter (phone/dial-up, product number DOL-012) will not work.  For more information on that device, see this page:
* https://www.gc-forever.com/wiki/index.php?title=Broadband_Adapter

The open source ETH2GC Ethernet Adaptor for GameCube and Swiss will not work well with FSP, as it's currently too slow.  See the notes below.  For now, a genuine GameCube Broadband Adapter is required. 

Swiss sees frequent updates from its authors, with constant improvements to features and game compatibility.  Always ensure you are running the latest release to ensure all features work, and that you have the most recent fixes to all parts of Swiss, including the most recent fixes for FSP support as well as general game compatibility. You can always find the latest release via this link (it will redirect you to the numbered release):
* https://github.com/emukidid/swiss-gc/releases/latest

You will need to place ISO images (uncompressed .iso as well as NKit files will work. Compressed .gcz files will not work) into your [[Generic ROMs folder]] under the location `roms/nintendo/gamecube/iso`.  A top level directory named `gamecube/swiss/games` also exists as a symlink back to the [[Generic ROMs folder]], and can be used as well. You can place games here from a computer via protocols such as [[Samba]], [[Netatalk]], [[FTP]], etc.

Optionally, you can buy a third party device that plugs into your memory card slot, and allows you to plug in an SD card storage device (or MicroSD within a MicroSD-to-SD converter).  Format this as FAT32, and it can be used to store settings for Swiss and remember settings after power off. These devices can be purchased cheaply from [Amazon](https://www.amazon.com/s?k=gamecube+sd+card), [AliExpress](https://www.aliexpress.com/wholesale?SearchText=gamecube+sd+card) or [eBay](https://www.ebay.com/sch/i.html?_nkw=gamecube+sd+card).

Similarly you can purchase an SD2SP2 device, which allows a MicroSD card to plug in to your Serial Port 2 on the underside of your GameCube.  Likewise, this can be used to store Swiss configuration data after power off.

It is recommended to invest in one of these SD card options, as saving your config to SD dramatically speeds up loading games after every power cycle. 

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

Once back in the main Swiss menu, press B (red button), and navigate to the eject icon on the bottom-right of the screen. 

Navigate to "File Service Protocol".  Note the name - do not get confused with "File Transfer Protocol".  With "File Service Protocol" you should see a note saying "Supports Game Boot".  Press A (green button).

You will see a message saying "Intializing Network".  Your GameCube will now attempt to enable the Broadband Adaptor, fetch an IP address via DHCP, and connect to the FSP share.  If successful, you should see three folders: `games` (where your games are located, linking back to the [[Generic ROMs folder]]), `swiss` (reserved for internal Swiss configuration), and `tmp` (system reserved for file operations).

### Manual config file editing

You can manually edit the Swiss config file saved to an SD card if you wish (the Swiss interface can be used as per instructions above, and saved to the config file instead if you prefer).

Firstly, connect your SD / MicroSD card to your computer.  If you have an SD card reader slot, use that.  Otherwise cheap USB SD card readers can be purchased.

If your SD / MicroSD card for Swiss is brand new, you can format it as FAT32 and create a `swiss` (lower case) folder in the top level.  Underneath this, create a `settings` folder (lower case), so that the full file structure is `swiss/settings`.  Within this settings folder, create a plain text file named `global.ini`.

If your SD / MicroSD card for Swiss has already been used previously and you've previously saved other Swiss settings, you will find this file in the same path: `swiss/settings/global.ini` on your card.

The parts of the file you need at the very least are as follows, but replace "XXX.XXX.XXX.XXX" with your RetroNAS device's IP address:

```
# Swiss Configuration File!
# Anything written in here will be lost!

#!!Swiss Settings Start!!
InitNetwork=Yes
FSPHostIP=XXX.XXX.XXX.XXX
FSPPort=2121
#!!Swiss Settings End!!
```

If the file exists already, only edit the items needed.  They should be already in the config file, but with blank configurations after them.

Save and exit the `global.ini` file.

Ensure your GameCube's Broadband Adaptor (DOL-015) is plugged into a network switch, and that you have a DHCP server on the same network.Plug the SD card into your GameCube and boot Swiss.  You'll see a message saying "Intializing Network".

Once in the main Swiss menu (which should show the contents of "sda:/", press B (red button), and navigate to the eject icon on the bottom-right of the screen. 

Navigate to "File Service Protocol".  Note the name - do not get confused with "File Transfer Protocol".  With "File Service Protocol" you should see a note saying "Supports Game Boot".  Press A (green button).   If successful, you should see three folders: `games` (where your games are located, linking back to the [[Generic ROMs folder]]), `swiss` (reserved for internal Swiss configuration), and `tmp` (system reserved for file operations).

## Audio Streaming titles

A small number of GameCube titles use a technology called "Audio Streaming" to play music.  These are listed here:
* https://www.gc-forever.com/wiki/index.php?title=Audio_Streaming

Swiss added Audio Streaming emulation for FSP support in v0.6r1290, and there are further fixes listed in v0.6r1362.  Please ensure you are running at least this version (the latest version is always recommended) before reporting any bugs with audio.

## ETH2GC

ETH2GC is an exciting new open source hardware project that aims to build a clone Ethernet device compatible with the GameCube and Swiss.  The project is hosted here:
* https://github.com/webhdx/ETH2GC

This device uses a ENC28J60 chip as its Ethernet controller, which is a 10Mbit/s (around 1MB/s) controller.  

The GameCube's optical drive can transfer data at 16 to 25Mbit/s, and its serial ports operate at a maximum speed of 27Mbit/s.

A genuine GameCube Broadband Adapter connects at 100Mbit/s to a capable switch, and is able to transfer data via FSP at speeds that can accurately simulate an optical drive via the 27Mbit/s serial port it connects to on the GameCube.  Similarly SD card storage devices for GameCube can all operate at serial port speeds, delivering 27Mbit/s speeds required for accurate optical drive speed simulation. 

ETH2GC's 10Mbit/s limitation means that this device isn't well suited for network game loading.  It is of course excellent for online play of compatible games, which is its design intent.  Hopefully future projects will see the inclusion of a 100Mbit/s Ethernet controller in future revisions as the price of components drops. 