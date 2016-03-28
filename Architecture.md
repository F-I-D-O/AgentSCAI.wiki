# Used technology
AgentAI is based on [BWAPI](https://github.com/bwapi/bwapi) and [BWTA2](https://bitbucket.org/auriarte/bwta2) libraries.

It's written in java, connection to BWAPI and BWTA is realised by [BWMirror](https://github.com/vjurenka/BWMirror).

# Bot design
AgentAI is not designed as an competetion bot, instead, it's some kind of framework to build upon. Therefore, all strategies it's curently using are lame and serve only as a demonstration of the bot functionality.

## Main ideas
AgentAI has these main ideas:
* **Multi-agent:** Bot is strictly agent-based. All in-game units is represented by an agent. Moreover, there are many agents who hasn't in-game representation.
* **Hierarchy:** As in the real army, AgentAI uses hierarchical chain of command. 
* **Abstraction and Isolation**: There is no information base or information manager. Subordinate unit has only local info, can request additional info from superior unit if it’s needed. Superior unit has only abstract info, but it has no idea about local situation
* **Non-deterministic behaviour**: All decisions can be made by random from the predefined set of activities. Now it's only partially implemented, but the system is designed the way that all decisions could be chosen from unlimited number of activities.

## Agents
Agents are the base element of the AI. Every frame, every agent run his logic. There are two base types of agents:
* **Unit Agent:** Represent unit in the game. Every unit has its own class.
* **Command Agent:** Represent some virtual unit. Most of the time it is some kind of commanding unit.

## Chain of Command
The chain of command is very strict and very versatile in the same time. When it comes to obedience, it's strict, subordinate agents has to obey the orders. But how they do that, is upon them. 

![Chain of Command](https://github.com/F-I-D-O/AgentAI/blob/master/wiki/chain%20of%20command.PNG)

Implementation of the chain of command is displayd in the picture. The number of levels in hierarchy is not limited. Minimal hierarchy (green in the picture) consist of commander, main command unit that distributes all resources, both materials and units, and unit agents. But you can create three, four or even more levels of hierarchy. 

### Order System
Order system is essential for AgentAI. Without orders, all agents behave according to theirs default goals, which means they do not cooperate. Through orders, a strategic goal could transform into conrete goal and activity in Unit Agents. 

![Order System](https://github.com/F-I-D-O/AgentAI/blob/master/wiki/order%20system.PNG)

As you can see in the picture, there are two kinds of orders:
* Order
* Goal Order

Orders cover some special simple actions, like information request from subordinate agent, or detaching some agents higher up in command chain. They are processed imediately in the frame they have been received.

Goal orders is used to change the goal of subordinate agent. New goal is saved in the goalOrder. The subordinate agent changes goal to the new goal, which possibly results in taking different actions. 

### Requests and Information Messages
Besides orders, agent can send request and information messages. They are very similar tools, they actualy only differs in the queue they are being puted to. 

The difference from orders is that you can send infos and requests to any agent, not just to the direct subordinate agents. Other difference is that processing request and infos is voluntary, it doesn't have to be implemented in agent. On the other hand, when agent send an order, it knows that it will be processed.

## Activities
Almost all AI logic is in activities. Whenever a strategy is planed, or unit go somewhere or attack, it's because the body of an activity say so. If someone would try to transform an existing Starcraft bot to AgentAI, most of the code should be put inside activities.

### Child Activities
Some activities are complicated, and are naturaly composed from different actions. To share such simple activities, there is a child activity system. Any activity can be run as a child activity from another activity. And as in the chain of command, there are no limitations about number of levels, so you can run child activity from another child activity.

### Activiy Lifecycle
Activity lifecycle can be seen in the picture below:
![Activiy Lifecycle](https://github.com/F-I-D-O/AgentAI/blob/master/wiki/Activity%20Lifecycle.png)

## Decision Making
Decicion making in AgentAI is done by choosing the activity to run. The most easy thing to do is to choose the activity by the current goal of the agent. But there can be other criteria, like player race or current game time. But that's still not all, actions can be chosen by combination of these parameters too. 

### Non-deterministic Decisions
To make use of many decision parameters and to make it more difficult for competitors, the random factor can be added to decision making. You can divide the interval between 0 and 1 (or 0% and 100%) to as many posible actions as you want. For example, you can say that if your goal is to rush and your opponent is Protoss, there is 0.7 chance to rush and 0.3 to expand instead. To see how it works, look at the picture below:

![Decision Making](https://github.com/F-I-D-O/AgentAI/blob/master/wiki/Decision%20Making.png)
