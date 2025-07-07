# OpenPS2Loader

## About

OpenPS2Loader ("OPL2") is an open source homebrew application for the Sony PlayStation 2 that allows custom loading of applications and games from optical discs, hard drives, USB drives and network locations via SMB.

The project is available here. It is in active development, so please ensure you are using the latest version:
* [https://github.com/ps2homebrew/Open-PS2-Loader](https://github.com/ps2homebrew/Open-PS2-Loader)

Latest builds (including pre-release and betas):
* https://github.com/ps2homebrew/Open-PS2-Loader/releases

## Video guide

To see a complete video guide covering the entire process of converting a disc game to ISO and launching it on a real PS2 over SMB, click the video link below:

[![Watch the video](https://img.youtube.com/vi/c3AldDYZ8_k/hqdefault.jpg)](https://youtu.be/c3AldDYZ8_k)

## Generic ROMs folder

Please see the notes about the [[Generic ROMs folder]] in RetroNAS. 

## RetroNAS server side install

Run RetroNAS and navigate to "Install things" -> "Sony PS2 OpenPS2Loader config".  This will install the prerequisite "Samba" item for you.

This will do several things:

* Install Samba
* Set the minimum Samba protocol so that OPL2 can communicate via the CIFS/SMBv1 protocol
* Create a "ps2" directory in your RetroNAS main path
* Create an "OpenPS2Loader" directory below "ps2", and share this out as a "ps2" share for OPL2 to use
* Create a directory structure below which OPL2 expects.

The OPL2 directory structure includes the subfolders:
* APPS (.elf format PS2 applications)
* ART (Game artwork, covers, etc) 
* CD (CD-ROM ISO images)
* CFG (Configuration)
* CHT (Cheats)
* DVD (DVD ISO images)
* LNG (Language files)
* POPS (POPStarter PS1 images)
* THM (Themes)
* VMC (Virtual Memory Cards) 

Place your PS2 games in "DVD" or "CD" (depending on whether they're a DVD or CD ISO image - usually the size will tell you, with CDs typically being under 750 MB, and DVDs from 1 - 4.7 GB).

## Username and password

By default RetroNAS will configure all services to run as the default "pi" user.  You will need to set both your RetroNAS/Linux password and your Samba password manually to match.

For your Linux password, either use [Cockpit](Cockpit) or run the command `passwd` as the "pi" user from the command prompt. 

For your Samba password, run RetroNAS and navigate to "Global Configuration" -> "Configure RetroNAS password". Ensure this is the same as your Linux password.

## Converting physical disc games to ISO images

Follow the excellent guide on the Redump website:
* http://wiki.redump.org/index.php?title=Disc_Dumping_Guide_(MPF)

Using their provided MPF (Media Preservation Frontend) tool and a standard DVD-ROM in your PC:
* https://github.com/SabreTools/MPF

Once the ISO image is created, copy it to either the `CD` or `DVD` folder under the ps2 share. (MPF will tell you which format the disc is).

## PlayStation 2 client install

You will need a PlayStation 2 that can boot OpenPS2Loader (see the [official OPL2 GitHub](https://github.com/ps2homebrew/Open-PS2-Loader) for guides). Please note that OpenPS2Loader is in active development.  If you find any problems with speed or performance, first make sure you are using the latest stable release. Failing that, test the latest beta to see if your specific game is fixed.

Once OpenPS2Loader is booted, press the Start button to bring up the configuration menu, then navigate to "Settings".

Set the option "ETH Device Start Mode" to "Auto".  Optionally set your "Default menu" to "ETH games".  Then hit "OK"

Next navigate to "Network Settings".  Configure your PS2 to be a unique IP address on your home network, and in the same network range as your RetroNAS RPi.

Under the section "SMB Server", put in the IP address of your RetroNAS device.  Leave the port as the default 445, set the share to "PS2".  Set your username and password to match what you configured above.

When done, select "RECONNECT".

Make sure you go back to the menu and choose "Save Settings" to make all of these changes permanent. 

Within OPL2's main menu, navigate to ETH games, and you should see any ISO images you've put into the "CD" or "DVD" folders of your RetroNAS device.  Press "X" on your controller to run the game. 

## Performance notes

These are the maximum theoretical read speeds of the various busses and devices on the Sony PlayStation 2.  Note that real world speeds don't always achieve these maximums for a variety of reasons, however these are worth considering when planning on which device you want to run games from, especially if they have long load times or utilise a lot of streaming video.

| Bus                  | Max speed Mbit/s | Max speed MByte/s |
| -------------------- | ---------------- | ------------------|
| USB 1.1 ports        | 12               | 1.5               |
| Memory card slot     | 24               | 3.0               |
| 32x speed CD-ROM     | 28.08            | 3.51              |
| 4x speed DVD-ROM     | 44.24            | 5.28              |
| Ethernet             | 100              | 12.5              |
| Hard disk            | 528              | 66                |

Notes on each interface:
* USB
  * Single duplex - reads and writes cannot happen simultaneously.  This makes latency worse. 
  * Performance loss on heavily fragmented data.  Dafragging storage can help. 
  * For games that expect DVD-level speeds, expect loading delays and/or video stuttering
* Memory card slot
  * Highly depended on media speed
  * Original PS2 memory cards wrote somewhere around the 130KB/s mark
  * Newer devices with performant MicroSD media can overcome this for read speeds, but are still capped to the bus speed
  * For games that expect DVD-level speeds, expect loading delays and/or video stuttering
* Optical drive
  * Has separate DVD and CD reading lasers that perform slightly differently
  * Read speeds are slower on the inner sections of the disc, faster on the outer sections, do to relative velocity
  * Consider these numbers the baseline for what PS2 games expected transfer rates to be
* Ethernet
  * This is the same speed whether using the network adapter on the fat PS2, or the built in Ethernet port on the slim PS2
  * The device connects at 100Mbit/s, however data transfer rates are less than this.  But in practice, faster than the optical drive
  * The underlying storage behind the Ethernet connection matters, however in practice even spindle drives have much lower latency and slightly higher bandwidth than the internal DVD-ROM, even factoring in network overhead
  * The underlying server hosting the network storage will have the benefit of read-cache, lowering latency even further
* Hard disk
  * This relates to the HDD adapter in fat PS2 models only.
  * There have been examples of people who have connected hard disks to slim PS2 models via soldering on the 40-pin IDE cable to the PS2 motherboard, however in practice this is extremely difficult
  * USB attached hard drives do not count - these are limited by the USB 1.1 bus
  * Despite being an ATA-66 connector, data transfer rates rarely reach the full 66MB/s, even when using newer SATA or SSD models
  * In practice, rates of up to 40MB/s can be achieved
  * IDE/SATA makes no difference.  SATA HDD adapters merely have a SATA to IDE converter built in, and are still connecting at IDE ATA-66 data rates
  * HDD latency is far lower than DVD-ROM, making data lookups quicker, similar to Ethernet. 

## OpenPS2Loader Game Compatibility Modes

OpenPS2Loader includes several options to tweak settings if games exhibit problems during loading, FMV/audio playback, etc. Refer to the following guides for more information:
* https://www.ps2homebrew.org/Open-PS2-Loader-User-Guide/game-settings.html
* https://www.ps2-home.com/forum/app.php/page/opl_modes

For individual game compatibility notes and suggested settings, check the following forum threads and compatibility databases:
* https://www.psx-place.com/threads/open-ps2-loader-game-bug-reports.19401/
* http://sx.sytes.net/oplcl/game.aspx
