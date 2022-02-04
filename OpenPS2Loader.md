# OpenPS2Loader

## About

OpenPS2Loader ("OPL2") is an open source homebrew application for the Sony PlayStation 2 that allows custom loading of applications and games from optical discs, hard drives, USB drives and network locations via SMB.

The project is available here. It is in active development, so please ensure you are using the latest version:
* [https://github.com/ps2homebrew/Open-PS2-Loader](https://github.com/ps2homebrew/Open-PS2-Loader)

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