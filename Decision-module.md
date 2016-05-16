Besides simple decisions, a more robust system for decision making exist in AgentSCAI. It's provided by decision module.

This system have these advantages over simple decisions (goal activity map):
* it can have othere decision parameters than goal
* it can decide by more than one parameter
* you can implement your own decision parameters
* it can decide the non-deterministic way

The disadvantage is that it's a complex system, so it could take a while to undertand how it works. The whole system is in the picture below:

![Decision Making](https://github.com/F-I-D-O/AgentAI/blob/master/wiki/Decision%20Making.png)

Now how (ie what a hell is on the picture): Each agent in AgentSCAI that you want to take decisions have to be registered in decision module. Every such unit have it's one map calle _decision tables map_. It's a literal name - it's a map of _decision tables_. Decision tables are mapped by _decision tables map key_. This key is nothing more than the list of _decicion parameters_ you want to be used by the unit.

We know the structure of the decision making system now, so how it works when some agent take decision?

1. It looks to one key from _decision tables map_ called _reference key_ (it's random _decision tables map key_ actually). 

2. New _decision tables map key_ instance is created from the reference key and it is initialized based on current agent/game state.

3. The new key is used to get the right _decision table_ from the _decision tables map_

4. Now it dpends eheter you want to use non-deterministic decisions. If not, the table contains onlz one row that is the chosen activity. Decision process is finished. For the non-deterministic decisions, wait a little bit.




