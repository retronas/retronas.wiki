# FAT

## About

FAT is the "File Allocation Table" file system, popular in many older operating systems, particularly MS-DOS.  It was originally developed in 1977 for use on floppy disks, and uses a variety of allocation tables sizes (typically 12, 16 or 32bit, which we then call "FAT12", "FAT16" or "FAT32").  These limitations will have impacts on the number of sectors and size of clusters that can be addressed, and from that the size of the partition and/or amount of data it can hold.

For more technical details on FAT, see the Wikipedia article:
* https://en.wikipedia.org/wiki/File_Allocation_Table


## Reasons to use FAT with RetroNAS

As RetroNAS tends to expose data via higher level protocols that don't need the specific features of FAT, typically FAT of any kind is NOT recommended.  At modern levels of data storage, FAT is prone to corruption on very large file systems, and requires lengthy manual scanning on unclean shutdown, known as "fsck" (File System Check) or "chkdsk.exe" (Check Disk) in various operating systems. 

For a good quality, reliable, modern filesystem to use with higher level protocols like [[Samba]], [[FTP]], [[HTTP]], [[FSP]], or other services, see [[BtrFS]].

Historically FAT has had good quality open source libraries available for it which has made it popular on open source and embedded projects (slightly more modern alternatives like exFAT had legally encumbered licenses which saw several lawsuites from Microsoft against open source users, however this has changed in recent years). 

There is, however, a single reason to use FAT with RetroNAS, and that is for the [[EtherDFS]] project.  EtherDFS is an extremely low level, lightweight protocol.  It uses layer 2 networking (no awareness of IP addressing) to share information (typically a Linux server talking to an MS-DOS client), and due to it's very lightweight nature requires a file system that mimics what MS-DOS expects, such as FAT. A specific note on EtherDFS is that MS-DOS+EtherDFS expect filenames in "8.3" format (i.e.: 8 characters for the filename portion, 3 characters for the file extension portion, and a period/dot in the middle).  More information is provided in the following sections. 

## How to make FAT file system

Creating a file system can be done either via the [[Cockpit]] GUI, or the command line.  Please be careful when creating file systems - this is often called "formatting" a file system, and will destroy all of the data on that file system.  If you point to the wrong device, you can irrecoverably wipe data in use, so always ensure to double check device names and IDs.

## Graphical method

The graphical method involves using [[Cockpit]].  See that page for a comprehensive guide, including a video on how to use it.  At time of format, the "VFAT" file system is the option you want to choose, regardless of how you will mount the file system later.

## Command line method

Linux provides the "mkfs" family of tools to create file systems and format disks.  "mkfs.vfat", "mkfs.fat" and "mkfs.msdos" are all the same tool (simply a symlink pointing them to the same binary).  Using these on the command line, you can use the following options as an example:

```
mkfs.vfat -F 32 -n NAME /dev/sdx1
```

Where:
* "-F" specifies the FAT size.  Typically 12, 16 or 32.  32 is recommended even if your client OS can't necessarily address FAT32 (for example, MS-DOS), however that's fine as this isn't the limitation of EtherDFS.
* "-n" specifies the file system or volume name.  This is recommended to be 8 characters or fewer, and all UPPER CASE.
* "/dev/sdx1" specifies the device and partition ID you want to format.  Take great care here.  This can be a real partition on a physical disk, a MD-RAID volume, an LVM logical volume, a loopback file, or many other options.  Examples of these will follow.

## Mounting the FAT volume

Linux offers several methods to mount FAT volumes. Typically the "vfat" mount type (i.e.: `mount -t vfat /dev/sdx1 /path/to/mountpoint`) is used, which allows advanced FAT features such as long file names to be used. Specific to [[EtherDFS]], it is recommended instead to use the "msdos" (i.e. `mount -t msdos /dev/sdx1 /path/to/mountpoint`) method.  This will use standard MS-DOS filename truncation, where long filenames will be shortened, and conflicting long filenames (e.g.: "longfilename1.txt" and "longfilename2.txt") will be shortened via the "~" method (i.e.: appearing as "LONGFI~1.TXT" and "LONGFI~2.TXT"). 

Mounting the file system can be done similarly in Linux's /etc/fstab (File System TABle) that mounts file systems at boot.  Specify "msdos" as the mount type here too.  

There is no restriction on how the file system was originally formatted or mounted.  You can re-mount at a later date as type "msdos" without losing data.  Just take note of the automatic file name shortening feature, and that it's not always obvious how the file system will choose to number the files "~1", "~2" and so on.

## Advanced usage

Here's an example of advanced usage for EtherDFS. Let's suppose we have a 10TB USB3 spindle hard disk attached to a Raspberry Pi 4, and have installed [[Samba]] on it to share files with both modern Windows 11 clients as well as retro Windows 95 clients.  We are going to assume the default RetroNAS path of `/data/retronas` and a SMB share named `\\retrosmb\retronas` exposing that top level, and we are going to assume that the file system has been formatted as [[BtrFS]].

Installing [[EtherDFS]] will create a real folder named `/data/retronas/dos`, which can be accessed via the SMB path `\\retrosmb\retronas\dos`. However by default this file system is the same as the entire file system for the 10TB USB3 disk. 

Our hypothetical `/etc/fstab` file in Linux will contain a line looking something like:

```
/dev/sda1  /data/retronas  btrfs  noatime,compress=lzo  0 0
```

Where `/dev/sda1` is our drive ID in Linux.  This might be referenced by UUID instead and point to an ext4 volume, so it could look like:

```
UUID=03ae24f3-47f0-406a-9218-fc88be809a7e  /data/retronas  ext4   defaults  0 0
```

Or something to these effects.

Let's create a loopback mounted FAT32 file system