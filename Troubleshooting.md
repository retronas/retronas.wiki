# Troubleshooting

Before asking for help online, please try the following basic tests.  For this, you will need to know the IP address your RetroNAS device is using.

* Check your client device's IP address as well.  RetroNAS should be on the same network/subnet as your client device.
* Networking is a complex topic, and difficult to offer catch-all advice for.  But in general most home users have a setup where:
  * Systems are on an IPv4 network, and have a subnet mask of `/24` or `255.255.255.0` (the same concept, written two different ways).
  * IP addresses are handed out by a DHCP server (typically on a home router), and can sometimes change on reboot if not configured to be static. 
  * IP addresses are broken into four "octets", which are numbers separated by a period or dot `.` symbol. These numbers can range from `0` to `255`.  
  * Your RetroNAS IP address and your client device IP address should look similar, except with the far-right octet (number between the dots) being unique to each device. 
  * So for example, your RetroNAS device might be `192.168.0.10` and your client device might be `192.168.0.25`.
  * Again, this is general advice only, and home networks can be configured quite differently depending on your specific setup, and the configuration of the router you use in your home network.  Please become familiar with your network, and how it is configured. 
* Try to ping the RetroNAS device by IP.  This at least lets you know if access by IP is working, and the problem is not somewhere on your network.  If you cannot ping by IP address, check your network settings, firewalls (whether these are physical devices, or software firewalls on Windows or Mac machines).  If you have installed RetroNAS in a VM, ensure it is on the same IP subnet as your other systems (typically this requires a "network bridge" setup, and not a "NAT" setup inside your VM software). 
* Try to ping the RetroNAS device by name.
  * If you have installed the [[Samba]] module (or any module that installs samba, such as [[OpenPS2Loader]], RetroNAS will install and configure both NetBIOS-NS and mDNS/Avahi/Bonjour and advertise itself as `retrosmb` on the network.  Ping the short name `retrosmb` to see if that resolves and responds.
  * If you have installed any of the [[Netatalk]] modules for old Apple AFP shares, RetroNAS will announce itself as `retroafp` via both the AppleTalk protocol and mDNS/Avahi/Bonjour.  Ping the short name `retroafp` to see if that resolves and responds. 
* Try to connect to services directly by IP
  * If you have installed the [[Samba]] module (or any module that installs samba, such as [[OpenPS2Loader]], Samba exposes shares. You can connect to these from Windows based hosts using UNC (Universal Naming Convention) paths.  In Windows Explorer, you can try to manually connect to the path `\\retrosmb`.  If that fails, try the same but replace the word `retrosmb` with the IP address of your RetroNAS device.
* If ping tests and connection tests work, but you are told that passwords or authentication fails, launch the RetroNAS menu and navigate to "Global Configuration" -> "Configure RetroNAS Password".  This tool will set passwords of both the RetroNAS Linux user, as well as any installed services to ensure that the various account and password databases of all configured services are all set to match. You may also need to run "Fix on-disk permissions" to reset disk-level permissions. After doing so, try your connections again.
* Install and use [[Cockpit]]. It is a comprehensive web-based Linux management tool, and will give you access to system status, running services, log files and more.  It's a great way for users who are unfamiliar with Linux to look deeper into system troubleshooting.  