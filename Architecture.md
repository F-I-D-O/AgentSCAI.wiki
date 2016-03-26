# Used technology
AgentAI is based on [BWAPI](https://github.com/bwapi/bwapi) and [BWTA2](https://bitbucket.org/auriarte/bwta2) libraries.

It's written in java, connection to BWAPI and BWTA is realised by [BWMirror](https://github.com/vjurenka/BWMirror).

# Bot design
AgentAI is not designed as an competition bot, instead, it's some kind of framework to build upon. Therefore, all strategies it's curently using are lame and serve only as a demonstration of the bot functionality.

## Main ideas
AgentAI has these main ideas:
* **Multi-agent:** Bot is strictly agent-based. All in-game units is represented by an agent. Moreover, there are many agents who hasn't in-game representation.
* **Hierarchy:** As in the real army, AgentAI uses hierarchical chain of command. 
* **Abstraction and Isolation**: There is no information base or information manager. Subordinate unit has only local info, can request additional info from superior unit if it’s essential. Superior unit has only abstract info, but it has no idea about local situation
* **Non-deterministic behaviur**: All decisions can be made by random from the predefined set of activities. Now it's only partialy implemented, but the system is designed the way that all decisions could by chosen from unlimited number of activities.

## Agents
## Chain of Command
### Order System
### Requests and Information Messages
## Activities
### Activiy Lifecycle
## Decision Making
### Non-deterministic Decisions
