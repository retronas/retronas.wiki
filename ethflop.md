# About
ethflop is DOS TSR that emulates a floppy disk, RetroNAS hosts the Linux server component on this tool. All traffic is transferred over raw Ethernet meaning the DOS machine and RetroNAS will need to be on the same LAN


# Installation
* Configure the network device for use with ethflopd (and EtherDFS) through the config menu
* Install the ethflopd option the RetroNAS menu.
* Confirm the service has started in the Services menu
```
Dec 07 20:44:45 raspberrypi systemd[1]: Started ethflopd L2 floppy emulator server for MS-DOS.
```

# DOS
** needs documentation/testing **

Install the DOS TSR and a packet driver


# References
* https://ethflop.sourceforge.net/
* https://ethflop.sourceforge.net/ethflop.txt
