Demo is a project that demonstrates features of the framework. There are five demonstration scenarios:

* BBSStarter: Demo AI playing as Terran. It has a very simple implementation of BBS (barracks barracks supply rush).
* OutbreakStarter: Demo AI for Zerg race. It attempts to do some expansion, but there is no attack/defense implemented.
* ProtossStarter: Demo AI playin as Protoss - only minerals gathering.
* Starter: Demo that shows how to use DecisionStorageModule and LearningModule.
* FormationDemoStarter: This demo shows how to implement some behavior centralized vs. decentralized way. It demonstrates the diferences on the formation example. 

For each demo, you have to set a corresponding race in [bwapi.ini](https://github.com/F-I-D-O/AgentSCAI/wiki/bwapi.ini-customization).

##Formation Test Scenario
This scenario shows how you can implement unit fomations centralized or decentralized way. It differs from other scenarios that shows how to build complete AI. It also requieres some configuration.

###Map installation
This scenario requires special map created for it from one of the [StarCraft benchmark maps](http://www.starcraftai.com/wiki/StarCraft_AI_Benchmarks). This map has built in units that can be used in formation. The map is located in the _maps_ directory in the demo project. You have to copy the map to the StarCraft maps folder located in .../StarCraft/Maps.

###bwapi.ini configuration
This scenario require some changes in BWAPI.ini (located in ..\StarCraft\bwapi-data\bwapi.ini):
* change the _map_ for the path to your map
* change _race_ to _Protoss_
* change _enemy\_race_ to _Terran_.
* change _game\_type_ to _USE_MAP_SETTINGS_


