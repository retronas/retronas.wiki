# gogrepo

GOG ("Good Old Games") is a DRM-free online store that sells a variety of games, old and new.  What sets them apart from other stores are features like:
* No DRM (Digital Rights Management) - you own and can play the games, even if GOG go offline, go bankrupt, or vanish.
  * https://en.wikipedia.org/wiki/Digital_rights_management
* Full installers are provided - you don't have to run their game client, you can just download and install games like the good old days
* Updates and DLC are provided too.  If patches come out, you can download and store the updates/patches, unlike buying physical games
* Extras are often provided. Old school manuals, artwork, soundtracks and more. All DRM-free and downloadable.

Remember friends, digital is not the enemy.  DRM is. 

More information can be found here:
* https://www.gog.com

gogrepo is a Python script that allows you to back up your entire GOG library, written by GitHub user "Eddie3", the original can be found here:
* https://github.com/eddie3/gogrepo

early 2022 the original project started failing to sync completely so we forked, fixed it and migrated RetroNAS across, our version can be found here
* https://github.com/sairuk/gogrepo

## Video guide:

This video guide demonstrates the steps require to authenticate with GOG and download your purchased games for offline, DRM-free backup. 

[![Watch the video](https://img.youtube.com/vi/Ah-bp8jY3P0/hqdefault.jpg)](https://youtu.be/Ah-bp8jY3P0)

## Install

Navigate to "Install things" and choose "gogrepo".

This will create a `gog` folder in the top level of your RetroNAS share, and all of your GOG games will be downloaded below this, as per GOG's internal naming convention.

## Running

Navigate to "Run Tools and Scripts", then "GOG - Download your GOG installers and extras"

### Log in to your GOG account

Choose "Authentication".  

There are two methods for authentication supported by the script

#### Login

Have your GOG username and password ready to enter.  These are not stored directly - he details are used to simulate a browser login and generate a cookie to store on-disk to allow you to download games.

Enter in your username/email-address when prompted, and your password.  The software will initiate a secure connection with the GOG servers, and store a login cookie in the home directory of the RetroNAS users (defaults to `/home/<retronas_user>/.gogrepo`).

NOTE: If GOG changes their login flow and/or 2fa is enabled this method may break, as an alternative login option see "Import a cookies file"

#### Import a cookies file
This option depends on an exported session cookie from an alternate source, generally a web browser (Firefox). Using an addon you are able to export site cookies to a Netscape formatted cookies file which can be imported by the gogrepo script to authenticate you with GOG. This is the most reliable authentication method as the "login flow" from the script is bypassed so any changes GOG do to the flow have zero impact.

gogrepo supports Netscape or LWP formatted cookies, the former will be converted to the latter on first use.

The firefox addon I have used for this purpose is https://addons.mozilla.org/en-US/firefox/addon/export-cookies-txt however you are advised to vet this addon yourself before use.

1. Login to your gog account using Firefox
1. Export the cookies for `gog.com` to `gog-cookies.dat` using the addon
1. Place `gog-cookies.dat` in the `<retronas_path>/config` folder (can use the samba share)
1. From the GOG menu run an `Import` operation to import the `gog-cookies.dat` to the correct place for the script


### Choose your Operating System

Select "Select OS".  Select any combination of Windows, Linux and Mac.  This will control which versions of games get downloaded.

### Choose your preferred language
Select "Select Lang".  Select you preferred language, default is English `en`.  This will control which region of games get downloaded.

### Sync your games list

Select "Synchronise my games list".  This will contact GOG servers and write a manifest file with all the games you own in the home directory of the RetroNAS users (defaults to `/home/pi/.gogrepo`).

Note that if your games list is large, this can take quite a while.  The new manifest file will not be written until the process is 100% complete (any errors will not overwrite your existing manifest file).

### Download and update a single game

If you want to download the latest installer for a single game, choose "Download/update a single game".  This will refresh the manifest for just that one game, and download the latest installer (for whatever OS you've specified).  

If you have an old version in your download folder, the installer will not touch the old version, but simply place the new version next to it.  How this works depends on individual games.  Some provide a main installer with separate patches, some provide entire new installers that are patched up to date.  This is entirely at the whim of the publisher.

### Download and update all games in the current manifest

Select "Download/update all games currently in my games list".  This will not update the manifest, merely download whatever is in the current version of the on-disk manifest (current at the last time you synchronised it).

### Update everything, download everything

Select "FULL - Synchronise games list & download/update all games".  This combines the manifest update and will either download or update the latest version of every single game in your full manifest list. 

Note that if your GOG library is large, this can take a LONG time and take up a LOT of space.  But it will serve as a complete backup of your entire library, 100% DRM free, and able to be installed offline or if GOG vanishes overnight. 

Remember friends, digital is not the enemy.  DRM is. 