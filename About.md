RetroNAS is a suite of tools designed to turn a low cost Raspberry Pi, old computer or Virtual Machine into a NAS (Network Attached Storage) device for retro PCs, microcomputers and consoles. RetroNAS aims to provide a user-friendly way to install a wide range of tools that support Network Attached Storage ("NAS") for older / retro systems.

You can use it as a central file store or backup server for your old and new computers and consoles, a NAS with far more space than your old systems can natively attach (far exceeding the 2TB limit of solutions like FAT32 formatted direct-attached drives), or as a file drop between various computers that may not be compatible with each other's various network file sharing tools. It also offers tools like proxies to help very old web browsers read and download information from the modern Internet.

It uses a number of open source tools to configure services and network protocols not found on modern NAS devices that are compatible with a large variety of retro systems.

In general, most of these services require a client with some sort of TCP/IP stack. There are exceptions however. e.g.: EtherDFS, as a dedicated Layer 2 protocol for MS-DOS machines with a packet driver and matching client software, or AppleTalk, Apple's pre-TCP protocol for AppleShare and AFP (Apple Filer Protocol) file sharing (although RetroNAS also supports AFP over TCP for newer Macs).

You will generally need to have some sort of home TCP/IP based network with the correct hubs/switches, cables and NICs (Network Interface Cards) for this to work.

For a complete guide and list of supported systems and protocols, see the [Wiki](https://github.com/retronas/retronas/wiki) section.

RetroNAS authors are entirely grateful to the wider open source computer and console development, preservation and hacking communities, all of whom constantly give away their hard work for free so that we can keep our old hardware alive, and preserve their contents.