**WIP - Doco and functionality is Experimental (and probably in its own branch atm)**

# Standalone Mode
The network will stand on its own and manage DHCP, NTP, DNS, etc for clients. All clients are considered retro.

By default
* ethernet adapter is network 10.99.1.x
* wlan adapter runs as an access point on 10.99.2.x
* no firewall is configured in this mode

# Configuration

## SSID
If you have not configured a custom ssid through the configuration a random one will be generated named `retronas-xxxxxxx`

## Password
A random password is generated at install time, you can check this password using the Config menu option

## Network Mode
You may select either `bg` 2.4G or `a` 5G the default is `bg`

# Installation
To install this preset navigate to the experimental network menu and select it from the presets menu

## Internet Access
Internet access once in this mode is the responsibility of the user to configure. One option may be add another ethernet adapter and configure it to connect to your main network.