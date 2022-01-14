# gogrepo

GOG ("Good Old Games") is a DRM-free online store that sells a variety of games, old and new.  What sets them apart from other stores are features like:
* No DRM (Digital Rights Management) - you own the data, even if GOG go offline
  * https://en.wikipedia.org/wiki/Digital_rights_management
* Full installers are provided - you don't have to run their game client, you can just download and install games like the good old days
* Updates and DLC are provided too.  If patches come out, you can download and store the updates/patches, unlike buying physical games
* Extras are often provided. Old school manuals, artwork, soundtracks and more. All DRM-free and downloadable.

More information can be found here:
* https://www.gog.com

gogrepo is a Python script that allows you to back up your entire GOG library, written by GitHub user "Eddie3", and can be found here:
* https://github.com/eddie3/gogrepo

## Install

Navigate to "Install things" and choose "gogrepo"

## Running

Navigate to "Run Tools and Scripts".

### Log on to your GOG account

Choose "gogrepo - Configure GOG account".  Have your GOG username and password ready to enter.  These are not stored.  The details are used to simulate a browser login and generate a cookie to store on-disk to allow you to download games.

### Download your games

Choose "gogrepo - download games", and select the option that matches your OS (GOG provide games for Windows, Mac and Linux, but not for 100% of their library). Choose the "ALL" option to grab everything.

Note that this can be very slow, and take many hours if your GOG collection is large and it's the first run.  On subsequent runs, only updated or new titles are downloaded (say, if you've bought a new game, or an existing game has had a patch). 