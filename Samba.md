# Samba

## About

Samba is an open source implementation of the family of protocols spanning across
* LANMan (Local Area Network Manager, including the NTLMv1 and NTLMv2 protocols)
* NetBIOS (Network Basic Input/Output System)
* SMB (Server Message Block)
* CIFS (Common Internet File System)
* WINS (Windows Internet Name Service)

Versions of SMB and CIFS span from the original early versions of LANMan and Windows for Workgroups developed between 1983 and 1992, and mass-market available as SMBv1 in Windows 95 and 98, right through to the current SMB 3.1.1 available in modern Windows 11.

Samba was originally developed by Andrew Tridgell via his analysis of the existing proprietary versions, and now sees active development by many individuals and companies around the world as one of the leading local area network file systems used in homes and businesses.

The main project page is here:
* [https://www.samba.org](https://www.samba.org)

And more general information about SMB and related protocols here:
* https://en.wikipedia.org/wiki/Server_Message_Block

## Video guide

Click to watch the video on YouTube.

[![Watch the video](https://img.youtube.com/vi/pwiUTBYiZQs/hqdefault.jpg)](https://youtu.be/pwiUTBYiZQs)

## Supported clients

Samba supports numerous clients, and RetroNAS configures Samba to dynamically support the oldest versions of the protocol right through to newer versions.  This happens automatically when the client asks to connect to the Samba server, and the protocol versions are negotiated. 

Windows 95 and newer natively support SMB via the Windows UNC notation, which can be used in Windows Explorer, in the Windows "run" dialogue box (accessed with the Windows+R key combination), or via Windows command line tools like `net use`, and then pointing to one of `\\ipaddress` (direct) or `\\retrosmb` if either DNS or NetBIOS are configured and working. 

Samba provides NetBIOS support internally, assisting older versions of Microsoft Windows in automatically discovering Samba servers on the network. 

Apple Mac OSX from 10.1 supports SMB connections via the "Go -> Connect to server" menu, and using the `smb://ipaddress` or `smb://retrosmb` if DNS, Bonjour or NetBIOS are working properly.

Apple Mac OSX 10.9 differentiates between CIFS/SMBv1 and SMBv2 by using the slightly different URIs `cifs://ipaddress` for CIFS/SMBv1 and `smb://ipaddress`.

Sony PlayStation 2 running the [OpenPS2Loader](OpenPS2Loader) homebrew can read PS2 ISO game images over SMBv1.

[MiSTer FPGA](MiSTer-FPGA) can mount CIFS shares and load ROM, ISO, BIN/CUE, VHD and many more image formats. 

[[XBox360]] can mount SMB servers to load games over network from RetroNAS.

## Apple Bonjour

Samba will advertise itself via Avahi (an open source version of the Zero-configuration protocols that make up Bonjour) to Mac clients.  More information here:
* [ZeroConf, Bonjour, Avahi](ZeroConf,-Bonjour,-Avahi)

RetroNAS will advertise itself as `retrosmb`, as conflicts between [Netatalk](Netatalk) and Samba require it to have a separate name to work with Avahi. 

## Installation

For regular SMB/CIFS installation, Run the "Install things" option in RetroNAS, and then "Samba" from the menu.  This will share the top level configure RetroNAS directory as "retronas".

To confirm Samba is installed and running, run RetroNAS and navigate to "Check services" -> "Samba".  You should see an output like:

```
● smbd.service - Samba SMB Daemon
     Loaded: loaded (/lib/systemd/system/smbd.service; enabled; vendor preset: enabled)
     Active: active (running) since Wed 2021-12-08 23:06:08 AEST; 22h ago
       Docs: man:smbd(8)
             man:samba(7)
             man:smb.conf(5)
   Main PID: 1247 (smbd)
     Status: "smbd: ready to serve connections..."
      Tasks: 4 (limit: 8987)
        CPU: 6.007s
     CGroup: /system.slice/smbd.service
             ├─1247 /usr/sbin/smbd --foreground --no-process-group
             ├─1289 /usr/sbin/smbd --foreground --no-process-group
             ├─1290 /usr/sbin/smbd --foreground --no-process-group
             └─1335 /usr/sbin/smbd --foreground --no-process-group
```

To extend this for PlayStation 2, choose "Sony PS2 OpenPS2Loader SMB Config".  This will create a "ps2" share that OpenPS2Loader ("OPL2") can use directly, and below it the following shares needed for OPL2.  See the [OpenPS2Loader](OpenPS2Loader) wiki page for details.

To extend this for the MiSTer FPGA, choose "MiSTer FPGA CIFS config".  This will create a "mister" share that can be accessed via the MiSTer cores when loading games and software.  See the [MiSTer FPGA](MiSTer-FPGA) wiki page for more details.

To extend this for XBox360, choose "Microsoft XBox 360 SMB config". This will create an "xbox360" share that can be accessed via a modded XBox360 running a custom dash to load games over the network. See the [[XBox360]] wiki page for more details. 

## Usernames and passwords

The default username for all RetroNAS shares is "pi", which was the default username for RPiOS.  It is recommended to keep this as default, however if required you can change it in RetroNAS by following the menus to "Global Configuration" -> "Configure RetroNAS User".  If this is changed, you will also need to run the "Fix on-disk permissions" item, as well as re-install most of your services.

It's advised to manually sync the user that all RetroNAS shares are exported as so that RPiOS/Linux and Samba match. Use "Global Configuration" -> "Configure RetroNAS Password" to set the passwords.

## Security

### SMB1 Security

There's quite a bit of misinformation around enabling SMB1 on home networks being a security risk. The cited attack being the infamous "EternalBlue" attack on Windows SMB1 servers:
* https://en.wikipedia.org/wiki/EternalBlue

Eternal Blue affects *Windows Servers* only, which includes Windows desktop versions that enable SMB1 and offer open shares.  This can be mitigated by disabling any shares on your retro Windows computers, and using them only as clients back to RetroNAS.

Samba (the software used by RetroNAS to offer SMB1) is NOT exploitable after Samba version 4.6.4.  RetroNAS and Debian use a fully security patched [Debian 11/Samba 4.13.X](https://packages.debian.org/bullseye/samba).

Samba will auto-negotiate the highest common level of the SMB protocol when clients connect in. It can simultaneously handle legacy SMB1 clients connecting in, as well as the very latest SMB 3.1.1 clients (Windows 10, Windows 11, modern macOS, and modern Linux clients like [[MiSTer-FPGA]]).  You can log on to your RetroNAS device via SSH and run the `smbstatus -vv` command to see every active connection and SMB protocol version used separately by each.

### NTLM Security

NTLM is a legacy challenge-response authentication system enabled by RetroNAS. It uses legacy hashing and encryption tools that are trivially crackable in the 21st century. In this regard, consider NTLM to offer as little security as plain-text protocols like [[FTP]] or [[Telnet]] that send usernames and passwords in cleartext, or [[FTP]], [[HTTP]], [[Telnet]], [[NFS]] versions 2 and 3 that send data unencrypted. 
* https://en.wikipedia.org/wiki/NT_LAN_Manager

This applies to DOS and Win9X/WinMe clients only.  If a modern SMB client connects (Windows 2000 and up, MacOSX/macOS, Linux, [[MiSTer-FPGA]] etc) these will auto-negotiate more modern protocol.  To see which clients are using which protocols, log on to your RetroNAS device via SSH and run `smb-status -vv`. 

## Items enabled

RetroNAS enables the following protocols, algorithms, tools and APIs, many of which are extremely insecure, but necessary for older systems to work:
* WINS (Windows Internet Name Service).  This is offered via the "nmbd" server (Samba NMB Daemon), often labelled "netbios-ns".  It uses TCP and UDP port 137 to convert hostnames to IPs for older Windows clients (deprecated in newer systems)
  * https://en.wikipedia.org/wiki/Windows_Internet_Name_Service
* NetBIOS.  Along with WINS, this is part of nmbd, and is the datagram layer ("netbios-dgm").  This uses TCP and UDP port 138. 
* SMB over NetBIOS.  This is an older version of SMB that ran on TCP and UDP port 139, labelled "netbios-ss" or NetBIOS Session Service. This is handled by Samba's "smbd". 
* SMB over TCP.  The modern version of the protocol, runs on TCP 445. This is also handled by Samba's "smbd". 
* NTLM (NT LAN Manager).  A family of authentication systems/protocols for older versions of Windows and SMB.  These have been long disabled due to security weaknesses, but enabling them allows much older versions of Windows SMB clients to connect and authenticate
  * https://en.wikipedia.org/wiki/NT_LAN_Manager
* LANMAN (LAN Manager) hash, a password hashing algorithm used in much older versions of Windows.  Very weak and easily broken. 
  * https://en.wikipedia.org/wiki/LAN_Manager

## Timeouts
Default samba `deadtime` is 168h, retronas was configured for a deadtime of 20m but as of commit [b2195cd9](https://github.com/retronas/retronas/commit/b2195cd970da126ee9967e2722b1758efdffcf54) this has been increased to 26h. See: https://github.com/orgs/retronas/discussions/117 for why

## Troubleshooting
- Ensure you have set the username and password after installing a samba service for the first time
- Look for bad password attempts `pdbedit -L -v`
- Test the share is functional directly from the retronas server
```
## install smbclient
# apt-get install smbclient
# smbclient -U pi //retronas/mister
Enter WORKGROUP\pi's password:
```
- try using the .\ sequence before the username to auth on the remote

## Further reading
* smb.conf: https://linux.die.net/man/5/smb.conf
* See Pierre32's excellent Medium blog for interesting things to do with EtherDFS and Samba on DOS and Windows: https://pierre32.medium.com/