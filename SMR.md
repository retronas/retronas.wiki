# SMR

## The problem

Shingled Magnetic Recording, or SMR hard drives, are a type of storage using spindle based hard disks where data from new tracks physically stored on the surface of a hard disk can partially overwrite data from other tracks, similar to how roof shingles/tiles overlap each other.

In theory this means that hard drives can store more data without needing to shrink the components or improve the technology of hard disks.  In practice this is fine for data that constantly overwrites in a sequential method, however causes performance problems for random IO, particularly on legacy file systems.  Data that exists on an underlying "shingle" cannot be updated in-place, and the drive has to move quite a lot of data around to manipulate a small chunk of data. 

SMR drives aren't always clearly labelled, and particularly with USB3 enclosures can be somewhat of a lottery when trying to purchases a large removable spindle drive. 

For more information about SMR, see the wikipedia page here:
* https://en.wikipedia.org/wiki/Shingled_magnetic_recording

## The solution

From Linux kernel 5.12 onwards, coupled with the [[BtrFS]] file system, this combination of software is now SMR-aware, using a family of technologies called "Zoned Storage".  For more technical details, see this website:
* https://zonedstorage.io/

RetroNAS users require two things to improve performance of SMR drives:

1) Linux Kernel 5.12 or newer. You can find out what version of the kernel you are running with the `uname -r` command.

2) The [[BtrFS]] file system on-disk.  See the linked wiki page for more details.

Note that this won't magically make SMR drives as fast as traditional spindle drives, however what it will do is optimise write, re-write, delete and trim operations to ensure the best possible performance from SMR style hard disks. 

## Installing Linux kernel 5.12 or higher

### Raspberry Pi OS

Raspberry Pi OS users simply need to update to the latest stable version of Raspberry Pi OS, which as of April 2022 supplies the 5.15 kernel.  This can be done via the following commands on the command line:

```
sudo apt update
sudo apt full-upgrade -y
```

Or alternatively, use [[Cockpit]] , browse to "Software Update", and update all available system software.

When complete, reboot the Raspberry Pi with the `sudo reboot` command or via [[Cockpit]] to apply the new kernel.

### Debian on Intel/AMD systems or VMs

Debian 11 Bullseye at time of writing (11.3 patch level, April 2022) supplies the 5.10 kernel.  To upgrade to a newer kernel, do the following:

1) Add the following line to your `/etc/apt/sources.list` repository file.  Note that if you have installed the [[Cockpit]] package in RetroNAS, this will already be added for you.  If you don't want to add the repository yourself, installing [[Cockpit]] is an easy way to achieve this.
```
deb http://deb.debian.org/debian bullseye-backports main contrib non-free
```

2) Update your repository cache:
```
sudo apt update
```

3) Install the new kernel from the "backports" repository:
```
sudo apt install -t bullseye-backports linux-image-amd64
```
Remember that "AMD64" is the architecture - this refers to the "x86_64" class of CPUs, including both Intel and AMD x86 64bit CPUs.

4) When complete, reboot the system with `sudo reboot`, and after reboot check the running kernel with `uname -r`.

