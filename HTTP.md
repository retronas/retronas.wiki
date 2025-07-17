# HTTP

## About

HTTP is the Hyper Text Transfer Protocol - the protocol commonly used to transfer content over the Internet, initially developed by "The Godfather of the Internet" Tim Berners-Lee, then working for CERN in 1989. 

Installing a HTTP server on RetroNAS allows exporting of the entire RetroNAS root directory via HTTP.  This can be browsed and downloaded by any attached system that has a web browser, whether that is graphical (e.g.: Netscape Navigator, Internet Explorer, etc) or command line (e.g.: lynx, etc). 

RetroNAS has multiple options for HTTP
* "lighttpd" httpd (HTTP Daemon, or service), which is an excellent, fast, resource-light implementation of the modern HTTP specification that is also backwards compatible with older HTTP 1.0 clients.
* "nginx" httpd a fully feature daemon

## Caution

Please note that this will replace any running HTTP server on your Pi.  If you are using your RPi for other web-based tasks (web servers and web development, Pi-Hole setups, etc) RetroNAS will probably break that functionality.  Please only install this feature on your RPi if you have no other tools that expect a traditional HTTP daemon running.

With that said, once installed, the web server will serve anything out of your RetroNAS share.  So you any simple web tool that runs happily via a URL and with simple HTML or PHP code will probably work, however that isn't supported. 

## Installation

Run RetroNAS and navigate to "Install" and select one of the following options (nginx is default)
* "nginx - HTTP/Web serverr"
* "lighttpd - HTTP/Web server". 

Note your RPi's IP address to use in the URL below.  

Note that all information is transmitted over plain text HTTP with NO encryption. 

## Usage

Open any HTTP 1.0 compatible web browser, and navigate to http://ipaddress/

Note that HTTP is read only by default, and you will only be able to download files from the RetroNAS/RPi.  You can optionally install web based applications, to extend this functionality, however that is outside of the scope of RetroNAS. 

# References
* https://nginx.org/
* https://www.lighttpd.net/
