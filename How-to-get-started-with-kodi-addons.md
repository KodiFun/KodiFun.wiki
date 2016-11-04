# Tools needed for development
Since i am working from a windows machine i need some tools to get on programming
The actual programming is done on kodi for windows
The test is done on a raspberry pi kodi connected to a tv screen

## [Github](www.github.com)
Writing code is fun but keeping it organized is something else, that is where github comes in.

## [Baretail](https://www.baremetalsoft.com/baretail/)
Baretail will read your log and keep the curser at the end of the file. also the highlighting is a neat feature while debugging

## [NOTEPAD++ & GIMP](http://portableapps.com/)

notepad ++ with the python plugin is all you need to get started writing code

## Getting stuff prepared for my first addon on the raspberry PI
### Mapping the directories
* Search for the PI in My Network
* Mine is called OPENELEC so i select it.
* We need to create some shares on the PI

### Open the directory Configfiles and edit samba.conf.sample 

Add this directory to get access to the real logfile

[Logfiles2]<BR>
path = /storage/.kodi/temp<BR>
available = yes<BR>
browsable = yes<BR>
public = yes<BR>
writable = yes<BR>

Add this directory to get access to your addon files(remember to put your addon auto update off)

[addons]<BR>
path = /storage/.kodi/addons<BR>
available = yes<BR>
browsable = yes<BR>
public = yes<BR>
writable = yes<BR>

Save it to samba.conf and reboot the PI
Go back to your Raspberry PI shares and map these two directories to a driveletter in windows.
 

