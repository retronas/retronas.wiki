# Telnet

## About

Telnet is a plain text, unencrypted remote access protocol used to grant remote terminal / command line interface access to computers and hardware devices.

SSH (Secure SHell) has replaced Telnet in modern systems as an encrypted alternative, however RetroNAS offers Telnet as an option for legacy systems that don't support encryption.

## Security warning

Telnet transmits all data including usernames, passwords, individual keystrokes and terminal output in unencrypted plain text.  It is trivial for anyone on the same network to "sniff" the traffic and see the data travelling back and forth.  If you install this tool, please ensure your device does not have a public IP address, and is on a network you control and trust. 

## Video guide

See a video guide on installing telnet and accessing it via a Windows 95 machine here:

[![Watch the video](https://img.youtube.com/vi/nsvgsNqXNnM/hqdefault.jpg)](https://youtu.be/nsvgsNqXNnM)


## Installation

Start RetroNAS and choose "Install Things" -> "Telnet"

Note your RetroNAS IP address, as you'll need to use it later.

## Usage

Start any TCP/IP capable Telnet client and simply connect to the IP address if your RetroNAS.

You'll likely need to enable "VT100" or "Linux" terminal emulation to properly handle things like newline and delete/backspace characters.

The username and password you will need will be the same as your RetroNAS system (defaults to the "pi" user and password you've set). 