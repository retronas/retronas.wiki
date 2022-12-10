# Netboot - Mac
Using dnsmasq + tftp-hpa, we wanted put support and dnsmasq-tftp is read only

target was to netboot os9

dnsmasq portion works, tftp returns this in verbose mode the the client stops the netboot and tries the next device (hdd)
```
sending NAK (4, Missing mode)
```

May require specific DHCP patches to operate


## Netboot MACOS9 (iMac G3)
You'll need OSX to unpack the dmg, no other tools i've tried have worked that includes (dmg2img, apfs-fuse, 7z etc), these notes will be a combination of gui/cli based ssh to the Mac OSX10 instance, and only focus on the English images

**needs to be fleshed out for final publish**

file comes back as `data` not anything useful
```
apple:~/Desktop appman$ file NetBoot9.dmg 
NetBoot9.dmg: data
apple:~/Desktop appman$ 
```

### Tools
- OSX (Tested 10.4)


### Method

#### Extract the NetBoot images
1. Download NetBoot9.dmg (md5:`3020b3968cb5448ad74da8ca3f11ff40`)
2. Drop NetBoot9.dmg onto your RetroNAS share (samba/afp)
3. Copy the dmg from RetroNAS to the local disk (Desktop used hereafter)
4. Mount the image `hdiutil attach ~/Desktop/NetBoot9.dmg`

```
$ hdiutil attach ~/Desktop/NetBoot9.dmg 
/dev/disk2          	Apple_partition_scheme         	
/dev/disk2s1        	Apple_partition_map            	
/dev/disk2s2        	Apple_Driver43                 	
/dev/disk2s3        	Apple_Driver43_CD              	
/dev/disk2s5        	Apple_Driver_ATAPI             	
/dev/disk2s6        	Apple_Driver_ATAPI             	
/dev/disk2s7        	Apple_Patches                  	
/dev/disk2s9        	Apple_HFS                      	/Volumes/NetBoot for Mac OS 9
```

5. ls the new Volume `ls -la "/Volumes/NetBoot for Mac OS 9/English/"`
```
apple:~ appman$ ls -la "/Volumes/NetBoot for Mac OS 9/English/"
total 160
drwxr-xr-x    5 appman  appman    170 Sep 19  2002 .
drwxrwxr-t   10 appman  appman    374 Sep 19  2002 ..
-rw-r--r--    1 appman  appman  79632 Jun 19  2002 About NetBoot.pdf
drwxr-xr-x    4 appman  appman    136 Sep 19  2002 NetBoot Desktop Admin
drwxr-xr-x    3 appman  appman    102 Sep 14  2002 NetBoot.pkg
apple:~ appman$ 
```
6. NetBoot.pkg is a directory, you'll want the NetBoot.pax.gz file from within it
7. Confirm the NetBoot.pax.gz md5
  * `ls -la "/Volumes/NetBoot for Mac OS 9/English/NetBoot.pkg/Contents/Resources/NetBoot.pax.gz"`
  * `cd  "/Volumes/NetBoot for Mac OS 9/English/NetBoot.pkg/Contents/Resources/"`
  * `md5 -r NetBoot.pax.gz` should be `8b7cf6b1894d87be17d2aef6fe600ee4`
8. Copy NetBoot.pax.gz to a temporary folder on the Desktop
  * `mkdir ~/Desktop/NetBootTemp`
  * `cp "/Volumes/NetBoot for Mac OS 9/English/NetBoot.pkg/Contents/Resources/NetBoot.pax.gz" ~/Desktop/NetBootTemp`
9. Unpack it NetBoot.pax.gz
  * `cd ~/Desktop/NetBootTemp`
  * `gunzip NetBoot.pax.gx`
  * `pax -r -f Netboot.pax`
10. Permit access to the new NetBootInstallation folder
  * `chmod 755 NetBootInstallation`
11. Copy the files out of the folder to your RetroNAS
  * `Applications HD.img` (md5:`0c280a5bad5ef681b0d4c31981550009`)
  * `Mac OS ROM` (md5:`3c08de22aeaa7d7fdb14df848fbaa90d`)
  * `NetBoot HD.img` (md5:`fc2614528cb9b2cb6685d76e0b766bbe`)


The rest is still too come, exciting right ... this is as far as I've gotten

#### Setup the folders
#### Install dnsmasq and tftp-hpa
#### Install mac-netboot dnsmasq config
#### Netboot the iMAC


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
* https://dnsmasq-discuss.thekelleys.org.narkive.com/vcvtBaJF/help-translating-dnsmasq-options-for-netboot-mac
* https://web.archive.org/web/20070609102336/http://www.bombich.com/mactips/netboot.html
* https://web.archive.org/web/20080706145146/http://developer.apple.com/documentation/MacOSX/Conceptual/BPSystemStartup/Articles/BootProcess.html
* https://www.linuxquestions.org/questions/linux-server-73/netatalk-on-debian-linux-2-6-18-for-mac-os9-netboot-726535-print/



* https://mac-classic.com/articles/open-firmware-basics/
* https://www.u58733p55594.web0093.zxcs-klant.nl/community/general-knowledge/a-guide-to-open-firmware-the-apple-bios/
* https://people.redhat.com/~thuth/blog/slof/2016/10/26/grub-netboot.html
* https://web.archive.org/web/20110610141437/http://playground.sun.com/1275/home.html
* https://en.wikipedia.org/wiki/Open_Firmware