# Troubleshooting

Before asking for help online, please try the following basic tests.  For this, you will need to know the IP address your RetroNAS device is using.

* Wired Ethernet is always recommended.  WiFi is convenient, but can often lead to problems, especially for old/retro network protocols. If you are using WiFi and experience issues, try a Wired Ethernet test as verification. 

* Check your client device's IP address as well.  RetroNAS should be on the same network/subnet as your client device.

* Networking is a complex topic, and difficult to offer catch-all advice for.  But in general most home users have a setup where:
  * Systems are on an IPv4 network, and typically have a subnet mask of `/24` or `255.255.255.0` (the same concept, written two different ways).
  * IP addresses are handed out by a DHCP server (typically on a home router). These can sometimes change on reboot if not configured to be static. If your home router has a web interface, try to log into it and see which devices have acquired which IP addresses. 
  * IP addresses are broken into four "octets", which are numbers separated by a period or dot `.` symbol. These numbers can range from `0` to `255`.  
  * Your RetroNAS IP address and your client device IP address should look similar, except with the far-right octet (the numbers separated by the dots) being unique to each device. 
  * So for example, your RetroNAS device might be `192.168.0.11` and your client device might be `192.168.0.22`. But other combinations can exist (network ranges starting with `10.` and `172.` are common in private/home networks too). 
  * Again, this is general advice only, and home networks can be configured quite differently depending on your specific setup, and the configuration of the router you use in your home network.  Please become familiar with your network, and how it is configured. 

* Try to ping the RetroNAS device by IP from the command line / terminal of your OS.  This at least lets you know if access by IP is working, and the problem is not somewhere else on your network.  If you cannot ping by IP address, check your network settings and firewalls (whether these are physical devices, or software firewalls on Windows or Mac systems).  If you have installed RetroNAS in a VM, ensure it is on the same IP subnet as your other systems (typically this requires a "network bridge" setup, and not a "NAT" setup inside your VM software). 

* Windows 11 can set networks to be either "Private" (trusted, like a private home network), or "Public" (untrusted, like hotel or cafe free public WiFi). If for some reason Windows 11 has set your home network to "Public", many network auto-discovery services won't work.  Try setting it back to "Private" following Microsoft's guide here:
  * https://support.microsoft.com/en-au/windows/essential-network-settings-and-tasks-in-windows-f21a9bbc-c582-55cd-35e0-73431160a1b9

* Try to ping the RetroNAS device by name.
  * If you have installed the [[Samba]] module (or any module that installs samba, such as [[OpenPS2Loader]], RetroNAS will install and configure both NetBIOS-NS and mDNS/Avahi/Bonjour and advertise itself as `retrosmb` on the network.  Ping the short name `retrosmb` to see if that resolves and responds.
  * If you have installed any of the [[Netatalk]] modules for old Apple AFP shares, RetroNAS will announce itself as `retroafp` via both the AppleTalk protocol and mDNS/Avahi/Bonjour.  Ping the short name `retroafp` to see if that resolves and responds. 

* Try to connect to services manually, and directly by IP
  * If you have installed the [[Samba]] module (or any module that installs samba, such as [[OpenPS2Loader]], Samba exposes shares. You can connect to these from Windows based hosts using UNC (Universal Naming Convention) paths.  In Windows Explorer, you can try to manually connect to the path `\\retrosmb` (note the direction of the slashes).  If that fails, try the same but replace the word `retrosmb` with the IP address of your RetroNAS device.
  * In older MacOSX (The "Big Cats" releases 10.0 "Cheetah" through to 10.8 "Mountain Lion", as well as the "California Locations" releases 10.9 "Mavericks" through to 10.15 "Catalina") installs, click "Go" -> "Connect to Server".  You can manually add servers here.  Depending on your MacOSX version, if you have installed [[Samba]], you can add services via addresses like `smb://retrosmb` (forcing SMB2+), `cifs://retrosmb` (forcing SMB1).  If you have installed [[Netatalk]], you can add services via addresses like `afp://retroafp`. If these fail, replace the `retrosmb` or `retroafp` names with the IP address of your RetroNAS device.
  * Newer macOS installs from macOS 15.5 "Sequoia" onwards have removed AFP support. However the SMB steps noted for MacOSX installs above can still be followed. 

* If ping tests and connection tests work, but you are told that passwords or authentication fails, launch the RetroNAS menu and navigate to "Global Configuration" -> "Configure RetroNAS Password".  This tool will set passwords of both the RetroNAS Linux user, as well as any installed services to ensure that the various account and password databases of all configured services are all set to match. You may also need to run "Fix on-disk permissions" to reset disk-level permissions. After doing so, try your connections again.

* Install and use [[Cockpit]]. It is a comprehensive web-based Linux management tool, and will give you access to system status, running services, log files and more.  It's a great way for users who are unfamiliar with Linux to look deeper into system troubleshooting.  