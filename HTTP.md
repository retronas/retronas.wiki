# HTTP

## About

HTTP is the Hyper Text Transfer Protocol - the protocol commonly used to transfer content over the Internet, initially developed by "The Godfather of the Internet" Tim Berners-Lee, then working for CERN in 1989. 

Installing a HTTP server on RetroNAS allows exporting of the entire RetroNAS root directory via HTTP.  This can be browsed and downloaded by any attached system that has a web browser, whether that is graphical (e.g.: Netscape Navigator, Internet Explorer, etc) or command line (e.g.: lynx, etc). 

## Installation

Run RetroNAS and navigate to "Install things" -> "lighttpd - HTTP/Web server". 

Note your RPi's IP address to use in the URL below.  

Note that all information is transmitted over plain text HTTP with NO encryption. 

## Usage

Open any HTTP 1.0 compatible web browser, and navigate to http://ipaddress/

Note that HTTP is read only by default, and you will only be able to download files from the RetroNAS/RPi.  You can optionally install web based applications, to extend this functionality, however that is outside of the scope of RetroNAS. 