## Required Software
The following software have to be installed prior to AgentAI:

* [Starcraft: Brood War](http://us.blizzard.com/en-us/games/sc/) - with latest patch (1.16.1.)
* [BWAPI](https://github.com/bwapi/bwapi) - latest version
* [BWTA2](https://bitbucket.org/auriarte/bwta2/overview) - latest version

Refer to the projects sites to learn how to install the software.

## Installation
### Download
Simply clone the repo to your machine. The project has two parts: **framework**, which you shoud not modify in any way and [demo](https://github.com/F-I-D-O/AgentSCAI/wiki/Demo) that demonstartes framework features.

### Configure BWAPI
Only configuration needed is one line in bwapi configuration file. It's located in: ...\StarCraft\bwapi-data\bwapi.ini. Change the line _ai = AI path_ to _ai = NULL_ 

### Project configuration
BWMirror currently don't support 64bit java. You have to set the JRE for the project to 32bit JRE. 

### Run
Simply run one of the [demo](https://github.com/F-I-D-O/AgentSCAI/wiki/Demo) scenarios from your IDE.