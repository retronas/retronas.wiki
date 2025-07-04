# Cockpit

## About

Cockpit is a web-based graphical configuration tool for Linux.  Originally developed by teams at Fedora and RedHat, it works with almost any Linux distribution to make administration easy for anyone from novice users to experienced admins.

See the main project page here:
* [https://cockpit-project.org/](https://cockpit-project.org/)

## Video

The follow video documents the installation process, as well as how to wipe wipe a USB attached SSD, format it, and mount it for RetroNAS services to use. Click to watch on YouTube.

[![Watch the video](https://img.youtube.com/vi/IyY80z5Vl_U/hqdefault.jpg)](https://youtu.be/IyY80z5Vl_U)

## Installation

Open RetroNAS and navigate to "Install things" -> "Cockpit web based Linux system manager".

To verify Cockpit installed and running, run RetroNAS and navigate to "Check services" -> "Cockpit". You should see something like the following confirming it's running:

```
● cockpit.service - Cockpit Web Service
     Loaded: loaded (/lib/systemd/system/cockpit.service; static)
     Active: active (running) since Thu 2021-12-09 21:44:26 AEST; 15min ago
TriggeredBy: ● cockpit.socket
       Docs: man:cockpit-ws(8)
    Process: 99947 ExecStartPre=/usr/lib/cockpit/cockpit-certificate-ensure --for-cockpit-tls (code=exited, status=0/SUCCESS)
   Main PID: 100004 (cockpit-tls)
      Tasks: 2 (limit: 8987)
        CPU: 1.743s
     CGroup: /system.slice/cockpit.service
             └─100004 /usr/lib/cockpit/cockpit-tls
```

Take note of your RPi/RetroNAS device's IP address, which we'll use next.

Ensure you've set the "root" user's password and know what it is.  You can do this from the command line by running the command `sudo passwd root` , and entering a new password twice for verification.

## Usage

Once installed, you open a web browser on any network connected machine and point it to http://ipaddress:9090/

You may get a certificate error when you first try to connect, as the server uses a self-signed TLS certificate.  You can tell your browser to allow the connection, typically by clicking "Advanced" and telling the browser to allow and continue.

You'll be presented with a login screen.  Log in as the "root" user with the matching password (see above on how to set that).

From here, you can configure numerous system options, review logs, see network throughput, etc.

## Troubleshooting
### Safari not working
Safari may not work with Cockpit and self-signed certificates, this may present as a login failure see [Issue #181](https://github.com/retronas/retronas/issues/181)

### root user access
To re-enable root user access, edit the `/etc/cockpit/disallowed-users` and remove the `root` user
