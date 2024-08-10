#  ROM Import

## About

This tool uses [Frédéric Mahé's](https://github.com/frederic-mahe) python scripts, which in turn use [Smokemonster's](https://github.com/SmokeMonsterPacks) SMDB ("Source Material DataBase") files.  See the project here:
* https://github.com/frederic-mahe/Hardware-Target-Game-Database

See the currently supported SMDBs here (although not all of these are used by RetroNAS yet. These will be added as more testing continues):
* https://github.com/frederic-mahe/Hardware-Target-Game-Database/tree/master/EverDrive%20Pack%20SMDBs

These files are meticulously curated by Smokemonster and other contributors to catalogue an enormous volume of video gaming history (I like to call this "video game archaeology"). Each entry is named correctly, and has numerous checksums (mathematically generated "digital fingerprints") of each title.  This ensures that if a file you have matches the database entry perfectly, it will be renamed and copied to a correct location on-disk.

If the filesystem below supports it, the files are copied using "hard links". These are a clever way to allow a single chunk of data on-disk to be referenced by multiple file locations.  The end result is that it can appear like the file exists in several places, but only takes up space once.

With this in mind, the tools also create numerous sub-directories, including their release region, "best of" lists from around the Internet to easily find great games, collection tagging (e.g.: games sorted by genre, input controller type, multiplayer type, etc) in sub-directories, all without taking up any extra space.

These are placed in the [[Generic ROMs folder]], so that any supported client attached can see these files. 

Astute users will notice that many of these SMDBs are designed for Everdrive Flash Carts, however they also work perfectly fine with [[MiSTer FPGA]] and many other software emulators.

## Installation

Run `sudo /opt/retronas/retronas.sh` and navigate to "Install things", then "ROM import from Smokemonster SMDBs". 

The installer will create the [[Generic ROMs folder]] titled `roms` in the top level of your RetroNAS share, as well as a folder called `romimport` in the top level also. 

## Usage

The tools do support zipped ROMs (files ending in the ".zip" extension), however for best results leave your files uncompressed. (Advanced users - consider using BtrFS as your file system and forcing compression at the filesystem mount level.  A detailed instruction page on this will be available in the future).

Copy your "unorganised" ROMs into the `romimport` folder in the top level of your RetroNAS device.  You can use any copy method you like - [[Samba]], [[Netatalk]], [[FTP]], SFTP/SCP, etc.  Filenames don't matter, as the tools match on checksum ("digital fingerprint").

Run `retronas` and navigate to "Tools" and then "ROM import via Smokemonster SMDBs".

You will see a page that explains the process and asks you if you wish to proceed.  Select "Yes" to run the tool.

The tool will update itself on each run from the latest SMDBs on GitHub, then scan selected SMDBs to copy the ROMs from `romimport` into the relevant sub-folder within `roms` - the [[Generic ROMs folder]], rename them as well as hardlink them to various sub-categories if relevant. They can then be accessed by connected client systems.

If you don't need the contents of the `romimport` folder, feel free to delete files from there after the tool completes.  However you should verify that all titles have appeared as you expect before doing so. 

After a scan completes, if you are missing any title they will be listed in the applicable _missing.txt file in the romimport folder.

The tool will never over-write existing games.  If you find some of the ROMs aren't imported, there are several possibilities:

1) The system in question hasn't been added to the tool yet within RetroNAS (please submit an issue in GitHub)

2) The specific game/title exists but isn't in the SMDB (if this is a commercially released game, that's quite unlikely.  If it's homebrew or a hacked game, it might be likely).

3) The version of the game you have is a bad dump or corrupt file.  This is more likely than you'd think, with a lot of very poor quality ROM collections floating around the Internet, which is why tools like these are so valuable.

# Limitations
All references to `roms` is intended to mean software as is located in the generic `<retronas_path>/roms` path. Importing to the `bios` path is not supported, this is an intentional limitation. The underlying project SMDBs do not have dedicated bios DBs for us to use.