# Netatalk

## About

Netatalk is an open source implementation of various Apple network, print and file sharing protocols ("AppleTalk", "AppleShare" and "AFP"), compatible with various versions of Apple's desktop operating systems over the years. More information on the history of the protocols and various versions can be found here:
* https://en.wikipedia.org/wiki/AppleTalk

The main project page can be found here:
* http://netatalk.sourceforge.net/

## Video guide:

Video guide here, please click to watch in YouTube.  Please note that since recording this video, much progress has been made on Apple II GS with GS/OS (System 6) and M68K Macs running non-TCP/IP AppleTalk and AppleShare.  A separate video will come for those in the near future.

For now, this video covers Mac OS 9.2.1 on an iMac G3, and Mac OS X 10.5.8 Leopard on an iMac G5.

[![Watch the video](https://img.youtube.com/vi/FAXcplgDKoY/hqdefault.jpg)](https://youtu.be/FAXcplgDKoY)

## Versions

RetroNAS offers 2 major versions of Netatalk, which target different age groups of Apple hardware.  These are incompatible with each other, and only one version can be run at a time on a RetroNAS install.

### Netatalk2

Netatalk2 is the older version of Netatalk, and includes full support for the AppleTalk protocol, as well as DDP (Datagram Delivery Protocol) AppleShare and AFP (Apple Filing Protocol).  This version also supports Bonjour and can advertise itself automatically on the network.

Netatalk2 is best suited to classic MacOS8, MacOS9, and Mac OS X versions 10.0 "Cheetah" to 10.1 "Puma" inclusive, however should work all the way up to Mac OS X 10.15 "Catalina".  All of these systems when connected to a wired Ethernet based network will automatically see file sharing services advertised by RetroNAS, either via AppleTalk or via Bonjour.

Netatalk2 may work on much older versions of Mac OS, however this is untested. AppleTalk was introduced to Mac System 2.0 and appeared on Apple IIGS, however these required LocalTalk hardware. There were LocalTalk to Ethernet bridges that allowed physical connection of LocalTalk systems to Ethernet:
* https://en.wikipedia.org/wiki/LocalTalk-to-Ethernet_bridge

Systems as early as 1993 (Apple Centris, Quadra, etc) featured AAUI ports with a plug in Ethernet transceiver:
* https://en.wikipedia.org/wiki/Apple_Attachment_Unit_Interface

Any Apple hardware featuring NuBus connections on the motherboard could attach Ethernet cards that supported it:
* https://en.wikipedia.org/wiki/NuBus

Systems such as 1995's PowerMac 7200 included a 10baseT Ethernet connector and shipped with System 7.5.2

### Netatalk3

Netatalk3 is a newer version of Netatalk, and drops support for classic protocols such as AppleTalk.  Instead it offers only AFP (Apple Filer Protocol), and relies on Bonjour to advertise its availability. 

Netatalk3 is best suited to Mac OS X versions 10.2 "Jaguar" (where Bonjour was first introduced) through to Mac OS X 10.15 "Catalina", which was the last version to support AFP. However Netatalk3 is confirmed working on classic MacOS9, but forces the user to manually enter the IP address of the server instead of being automatically discoverable. 

Later versions of macOS (from mac OS 11 "Big Sur" and newer) should instead use [Samba](Samba).  Samba can be installed side-by-side with Netatalk (or any other family of protocols RetroNAS supports). 

### Choosing a version

Netatalk2 is the older codebase, slightly slower for newer Macs, and appears to have lower limits on how many client systems can connect simultaneously (this is untested however, although RetroNAS arbitrarily sets the limit to 99 connections). It is auto-discoverable by all classic Mac OS8, OS9 and OSX clients (tested and confirmed), and is likely to be far more compatible with older Mac OS and Apple System software.

Netatalk3 is the newer codebase, and anecdotally appears slightly faster for newer Macs, with higher connection limits on concurrent systems.  It is only auto-discoverable by Mac OS X 10.2-10.15 systems, however older systems can manually connect to the IP address of RetroNAS (tested and working in classic Mac OS9).

## Installation

Start RetroNAS and select "Install things", and then either Netatalk2 or Netatalk3 based on your client system requirements. 

## Usage

For Mac OS 9 with Netatalk2 installed browse to Chooser, click AppleShare, and "retroafp" should appear.  Double-click and log in with the username (defaults to "pi") and password you use in RetroNAS.

For Mac OS 9 with Netatalk3 installed, browse to Chooser, click AppleShare, and then click the "Server IP Address" button.  Put in your RetroNAS IP, and log in with the username (defaults to "pi") and password you use in RetroNAS.

For Mac OS X (any version of Mac OS X or Netatalk), click Go -> Connect to Server, and type in `afp://ipaddress`. Connect with the username (defaults to "pi") and password you use in RetroNAS.

For Mac OS X 10.2 or newer with Netatalk3, you can also optionally click Go -> Network, and `retroafp` should appear in your browse list with the icon of a Mac Pro G3.  Connect with the username (defaults to "pi") and password you use in RetroNAS.
