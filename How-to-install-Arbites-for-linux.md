## To install Arbites in linux distros that support .deb packages, follow the instructions below

First, we will install mono-complete from apt:

```
sudo apt-get install mono-complete
```

Then we could install the .deb package for arbites:

```
URL='http://raw.githubusercontent.com/blahlicus/arbites-family/master/release/Deb/arbites_1.2-0.deb'; FILE=`mktemp`; wget "$URL" -qO $FILE && sudo dpkg -i $FILE; rm $FILE
```

The postinst command in the .deb script also adds your user to the dialout usergroup in order to access the serial ports necessary for key rebinding without root privileges.