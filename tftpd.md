# About
Trivial File Transfer Protocol 

# Integration
RetroNAS implements tftp support through the installation of the package `tftpd-hpa`

We have chosen a dedicated package like tftpd-hpa due to support for netbooting macs using custom BOOTP/DHCP criteria, where dnsmasq tftp is lacking support.

# References
* https://en.wikipedia.org/wiki/Trivial_File_Transfer_Protocol