# Docker

The RetroNAS project often has people asking for a "Docker version", which ends up being a longer discussion than most people initially realise.  This page aims to document some of the challenges and limitations of Docker as an option for rolling out RetroNAS.

## Not a single system

RetroNAS isn't a single system, or single file sharing protocol. It's a collection of Ansible playbooks that install a wide array of network file and data sharing protocols on a Debian-based operating system.  Some of these are modern TCP or UDP based protocols, and some are not.  Some of these require dedicated access to a specific port number, and some do not.  These are explained in more detail below. 

## TCP/UDP Port conflicts

For protocols that utilise modern TCP/UDP ports, many clients built in to operating systems expect these to run on specific ports.  For example, SMB (aka CIFS or [[Samba]]) expects to send data over TCP port 445 (and older versions also utilising TCP and UDP ports 135, 137, 138 and 139 for related protocols).  Running an SMB server on Docker requires mapping TCP/445 back to the docker container.  However if the host system is already running SMB, this port is in conflict.  (The same is true for other protocols too - [[HTTP]], [[FTP]], etc). 

A simple example here is a NAS system like UnRAID or TrueNAS with an existing SMB service, and then attempting to run "RetroNAS" (Samba) inside docker.  This cannot work with Docker's default setup. 

## Non-IP protocols

RetroNAS can optionally install several non-IP protocols and services.  Some of these include 
* [[EtherDFS]] - OSI layer 2 (MAC address layer) data sharing for DOS
* [[Netatalk]] - Apple Filer Protocol, and for Netatalk2, this supports DDP (Datagram Delivery Protocol)

With Docker's default network configuration, none of these sorts of protocols work. 

## Docker's default network

By default, docker sets up a [Bridge](https://docs.docker.com/network/drivers/bridge?target="_blank") network device.  This is a separate device on the host with a unique subnet (i.e.: a different network address range).  Ports for services running inside container are individually forwarded from the host's IP back to the internal Docker container.  As above, this doesn't work for:
* Conflicting ports already in use (e.g.: if the host runs SMB, and you want a Docker container also running SMB)
* non-TCP/UDP protocols such as EtherDFS, Netatalk, etc. 

## Possible solutions and their challenges

Docker offers other network "drivers" such as [ipvlan](https://docs.docker.com/network/drivers/ipvlan?target="_blank") and [macvlan](https://docs.docker.com/network/drivers/macvlan?target="_blank").  These give Docker the ability to present virtual devices on the same subnet as the host system to containers.  There are challenges however:

* This is not configured by default, and requires users to set them up in advance.  There's no easy way for a RetroNAS container to know this prior to install. 
* Users need to understand networking, pre-define their gateways on the correct subnet addressing, etc
* By default, Docker does not allow host-to-container communication.  The container can see other systems and the Internet, but not the host it's running on.  This limits the ability to do things like loopback-mount other protocols from the host, log in to the container from the host, or do things like use DNS, [[ZeroConf,-Bonjour,-Avahi]], etc. 
* Direct storage mapping may work, however permission management then becomes tricky. 

The desire for a Docker container is often to "simplify the install process", however with all of this extra complex configuration required, the end result is often more complex than the alternative (a virtual machine, old computer, Raspberry Pi, etc). 

## Further discussion

See the [RetroNAS Discussions](https://github.com/orgs/retronas/discussions?discussions_q=docker) section for more information on Docker, progress towards offering it, and if you wish to help the development. 