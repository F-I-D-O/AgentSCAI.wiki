## Required Software
The following software have to be installed prior to AgentAI:

* [Starcraft: Brood War](http://us.blizzard.com/en-us/games/sc/) - with latest patch (1.16.1.)
* [BWAPI](https://github.com/bwapi/bwapi) - latest version
* [BWTA2](https://bitbucket.org/auriarte/bwta2/overview) - latest version

Here are brief guide to install required software. For the detailed description, refer to the projects sites.

### StarCraft
For runing the AI, you need an original starCraft: Broodwar. It can be bought for example on the [blizzard website](http://us.blizzard.com/en-us/games/sc/). 

After game installation, you have to install the 1.16.1 patch. It can be downloaded from the [blizzard article about patching classic games](https://eu.battle.net/support/en/article/200684). Select StarCraft in the select box and download the windows version of the BroodWar patch.

### BWAPI
BWAPI installer can be downloaded from the [BWAPI release page](https://github.com/bwapi/bwapi/releases). Download the latest version installer and install BWAPI.

After completed installation, locate the chaoslauncher.exe file taht shoul be located in BWAPI/Chaoslaunecher. First, right click the file, then go to properties, go to compatibility tab and check the run as administrator. 

Now run the chaoslauncher.exe. The window with many checkboxes apear, you have to check here the BWAPI. For the better comfort, check the W-MODE too (windowed mode).


## Installation
### Download
Simply clone the repo to your machine. The project has two parts: **framework**, which you shoud not modify in any way and [demo](https://github.com/F-I-D-O/AgentSCAI/wiki/Demo) that demonstartes framework features.

### Configure BWAPI
Only configuration needed is one line in bwapi configuration file. It's located in: ...\StarCraft\bwapi-data\bwapi.ini. Change the line _ai = AI path_ to _ai = NULL_ 

### Project configuration
BWMirror currently don't support 64bit java. You have to set the JRE for the project to 32bit JRE. 

### Run
Simply run one of the [demo](https://github.com/F-I-D-O/AgentSCAI/wiki/Demo) scenarios from your IDE.