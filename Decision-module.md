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

4. Now it dpends eheter you want to use non-deterministic decisions. If not, the table contains only one row that is the chosen activity. Decision process is finished. For the non-deterministic decisions, wait a little bit.

## Non-deterministic decisions
To make use of many decision parameters and to make it more difficult for competitors, the random factor can be added to decision making. You can divide the interval between 0 and 1 (or 0% and 100%) to as many posible actions as you want. For example, you can say that if your goal is to rush and your opponent is Protoss, there is 0.7 chance to rush and 0.3 to expand instead. 

In the decisin making system, non deterministic decisions is provided bz _decision tables_. You can add more than one row to decision tables to make the process non-deterministic. Each row contain chosen activity and the probability that the row will be chosen.

