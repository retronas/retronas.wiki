# Supported clients

This list of supported clients is incomplete. If you find other systems that work well with RetroNAS, please contact the authors.

For each item in the list, a link is provided to the specific tool/service documentation. In manufacturer alphabetical order:

## Apple GS/OS, System 6 - 7, Classic Mac OS 8 - 9
* [Netatalk](Netatalk) - AFP (Apple Filing Protocol, including AppleTalk over DDP (non-IP))
* [FTP](FTP) - File Transfer Protocol
* [[PyGopherd]] Gopher protocol for file browsing/sharing
* [HTTP](HTTP) - Hyper Text Transfer Protocol
* [WebOne](WebOne) - HTTP 1.x proxy for web browsing on old browsers

## Apple MacOSX 10.0 - 10.15
* [Netatalk](Netatalk) - AFP (Apple Filing Protocol, including both DDP and IP based AppleTalk)
* [Samba](Samba) - LANman, SMB, CIFS file sharing, auto-negotiating support for SMB1/2/3
* [OpenSSH](OpenSSH) - SSH, SFTP and SCP remote access and file sharing
* [FTP](FTP) - File Transfer Protocol
* [HTTP](HTTP) - Hyper Text Transfer Protocol
* [WebOne](WebOne) - HTTP 1.x proxy for web browsing on old browsers

## Apple macOS 11 - 12
* [Samba](Samba) - LANman, SMB, CIFS file sharing, auto-negotiating support for SMB1/2/3
* [OpenSSH](OpenSSH) - SSH, SFTP and SCP remote access and file sharing
* [FTP](FTP) - File Transfer Protocol
* [HTTP](HTTP) - Hyper Text Transfer Protocol

## Atari 8-bit
* [[TNFS]] - Lightweight file sharing protocol designed for 8-bit computers

## Commodore Amiga
* [[TCPser]] - Hayes modem BBS / dialup emulation over serial connections

## Microsoft MS-DOS 5.x - 7.x, FreeDOS 1.x
* [EtherDFS](EtherDFS) - lightweight layer2 file sharing for MS-DOS
* [Samba](Samba) - LANman/NTLM, SMB, CIFS file sharing
* [FTP](FTP) - File Transfer Protocol
* [[PyGopherd]] Gopher protocol for file browsing/sharing
* [HTTP](HTTP) - Hyper Text Transfer Protocol
* [WebOne](WebOne) - HTTP 1.x proxy for web browsing on old browsers
* [Telnet](Telnet) - Legacy remote access terminal/CLI connection
* [[TCPser]] - Hayes modem BBS / dialup emulation over serial connections

## Microsoft Windows 95 - 11
* [Samba](Samba) - LANman/NTLM, SMB, CIFS file sharing, auto-negotiating support for SMB1/2/3
* [FTP](FTP) - File Transfer Protocol
* [[PyGopherd]] Gopher protocol for file browsing/sharing
* [HTTP](HTTP) - Hyper Text Transfer Protocol
* [WebOne](WebOne) - HTTP 1.x proxy for web browsing on old browsers
* [Telnet](Telnet) - Legacy remote access terminal/CLI connection

## Microsoft XBox (aka "OG XBox")
* [[extract-xiso]] Extract XBox ISO image contents to be compatible with XBox custom dash / loaders
* [xboxmanager](https://github.com/sairuk/cockpit-xboxmanager) Experimental tool to push/pull games to/from an XBox on the network

## Microsoft XBox 360
* [[Samba]] - SMB1 enabled for XBox 360. Check this documentation to set the username and password
* [[XBox360]] - dedicated config and documentation specific to the console side setup

## MiSTer FPGA
* [Samba](Samba) - LANman, SMB, CIFS file sharing (MiSTer auto-negotiates to SMB3)
* [MiSTer FPGA](MiSTer-FPGA) specific configuration

## Nintendo 2DS and 3DS, New Nintendo 2DS and 3DS, with homebrew mods
* [[3DS QR Codes]] - generate QR codes for CIA packages to install via FBI homebrew installer

## Nintendo GameCube
* [[FSP]] - Lightweight ISO booting via Swiss and the GameCube Broadband Adaptor

## Sinclair ZX Spectrum
* [[TNFS]] - Lightweight file sharing protocol designed for 8-bit computers

## Sony PlayStation 2 with OpenPS2Loader
* [[Samba]] - SMB1 enabled for PlayStation 2 + OpenPS2Loader. Check this documentation to set the username and password
* [OpenPS2Loader](OpenPS2Loader) specific configuration
* [[nbd-client]] Remotely connect to a PS2 HDD with the console running OpenPS2Loader's NBD
* [[hdl-dump]] Push games to PS2 HDD
* [[pfsshell]] Manage data on PS2 HDD

## Sony PlayStation 3 with CFW/HEN and MultiMan or webMAN-MOD
* [ps3netsrv](ps3netsrv) - PlayStation 3 network game booting and file streaming

## UNIX / Linux / BSD
* [[OpenSSH]] Secure/encrypted remote file copying and command line
* [[Telnet]] Legacy unencrypted remote command line
* [[NFS]] UNIX Network File system versions, auto-negotiates versions 2, 3 or 4
* [[PyGopherd]] Gopher protocol for file browsing/sharing