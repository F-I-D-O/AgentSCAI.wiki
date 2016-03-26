# Used technology
AgentAI is based on [BWAPI](https://github.com/bwapi/bwapi) and [BWTA2](https://bitbucket.org/auriarte/bwta2) libraries.

It's written in java, connection to BWAPI and BWTA is realised by [BWMirror](https://github.com/vjurenka/BWMirror).

# Bot design
AgentAI is not designed as an competition bot, instead, it's some kind of framework to build upon. Therefore, all strategies it's curently using are lame and serve only as a demonstration of the bot functionality.

## Main ideas
AgentAI has these main ideas:
* Multi-agent: Bot is strictly agent-based. All in-geme units is represented by an agent. Moreover, there are many agents who hasn't in-game representation.
* Hierarchy: As in the real army, AgentAI uses hierarchical chain of command. 