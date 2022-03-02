# Netboot - Mac
Using dnsmasq + tftp-hpa, we wanted put support and dnsmasq-tftp is read only

target was to netboot os9

dnsmasq portion works, tftp returns this in verbose mode the the client stops the netboot and tries the next device (hdd)
```
sending NAK (4, Missing mode)
```

May require specific DHCP patches to operate

### References
* https://discussions.apple.com/thread/765305  extract netboot/applications .img from dmg
^ https://www.betaarchive.com/forum/viewtopic.php?t=28133
* https://keith.github.io/xcode-man-pages/bootpd.8.html
* https://lists.thekelleys.org.uk/pipermail/dnsmasq-discuss/2010q1/003638.html
* https://github.com/jekkos/netboot-osx
* http://mike.passwall.com/macnc/ahowto.html
* https://docs.google.com/spreadsheets/d/19EqaMTb7nOM0llvNgqG3gFjYa-QxPuvVWH8KtNdCJbc/edit?authkey=COLI2e4G&authkey=COLI2e4G#gid=0
* https://www.macos.utah.edu/documentation/system_deployment/netboot/netboot_overview/mainColumnParagraphs/09/document/Inside_NetBooting.pdf
* https://en.wikipedia.org/wiki/Timeline_of_Macintosh_models
* https://discussions.apple.com/thread/2016695
* https://wiki.fogproject.org/wiki/index.php?title=FOG_on_a_MAC
* https://www.macos.utah.edu/documentation/administration/setup_netboot_service_on_mac_os_x_10.6.x_client.x_client/setup_netboot_service_on_mac_os_x_10.6.x_client-script.html
* https://web.archive.org/web/20070609102336/http://www.bombich.com/mactips/netboot.html
* http://macintoshios.blogspot.com/2018/01/if-your-netboot-clients-cant-start-up.html
* http://ecanet.ir/dhcp-option-list/
* https://github.com/cabal95/pybsdp
* https://www.deploystudio.com/
* http://ivanx.com/a2server/
* https://cpb-us-e1.wpmucdn.com/sites.psu.edu/dist/1/1567/files/2015/07/Free_your_Netboot_server_with_BSDPy.pdf
* https://github.com/RasppleII/a2server/blob/master/scripts/a2server-5-netboot.txt
* https://github.com/jamf/NetSUS/commits/master/NetBoot/usr/local/sbin/pybsdp
* https://github.com/jamf/NetSUS/blob/master/NetBoot/usr/local/sbin/dhcp-4.2.4-P1_dhcp.c.patch
* https://github.com/wdas/reposado
* https://grahamgilbert.com/blog/2015/04/13/more-fun-with-autonbi/
* https://static.afp548.com/mactips/netboot.html