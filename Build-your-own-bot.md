To build your own bot, follow these simple steps
## Prerequisities
Before proceed this guide, check that you have already completed the [installation guide](https://github.com/F-I-D-O/AgentAI/wiki/Installation).
## Try the demo
To prevent posible confusion, try run the [demo](https://github.com/F-I-D-O/AgentSCAI/wiki/Demo) before you change anything. If you encounter any problems here, check the [FAQ](https://github.com/F-I-D-O/AgentAI/wiki/FAQ)
## Build your own AI
For build your own AI, you can either edit the [demo project](https://github.com/F-I-D-O/AgentSCAI/wiki/Demo), start a new AI from empty project (in root folder, named emptyAI) or even create new maven project. Just remeber to set your IDE to run the project using 32bit Java.

If you have the project created, you can start coding. Building AI on AgentSCAI framework can be divided to this areas (from the easiest to the complicated):
* Change simple decisions for units
* Create your own actions
* Add your own units
* Decisions 
* Implement your own commander

### Change simple decisions
The first step in changing the AI is to modify simple decisions. You can see how to do that in the demo starters in the method `setGoalActivityMaps`. For each agent you want to modify, you have to do three things:

1 - get default goal activity map from the unit: `Map<Class<? extends Goal>,Activity> defaultActivityMap = new YourAgent().getDefaultGoalActivityMap();`

2 - add new goal->decision rule: `defaultActivityMap.put(YourGoal.class, new YourAction());`

3 - add modified goal activity map to GameAPI: `GameAPI.addSimpleDecisionMap(YourAgent.class, defaultActivityMap);`

Now the new simple decision is set. You can set as many decisions as you like by repeating step 2. Complete example from the starter:

    Map<Class<? extends Goal>,Activity> defaultActivityMap = new BuildCommand().getDefaultGoalActivityMap();
    defaultActivityMap.put(BBSBuildGoal.class, new BBSBuild());
    GameAPI.addSimpleDecisionMap(BuildCommand.class, defaultActivityMap);

There is also a [video tutorial](https://youtu.be/WaUo_MX-CNM) showing how to change simple decisions.

### Create your own activities
Creating your own action is essential. It's the breaking point where your AI start to do something new. 

To create new action, you have to overide either the `Activity` class or some activity derived from it. When you create your activity, you have to implement at least four abstract methods:

1 - `equals`: the equality of two activities. You should implemetn this method the way that it doesn't matter what phase of the activity the agent doing.

2 - `create`: create method is similar to copy constructor. You should copy all properties **that does not represent the state** of the activity to the new instance.

3 - `performAction`: main activity method, this method is called every game frame. Main activity logic belongs here.

4 - `init`: this method is called in first frame of this activity. You could initialize the state of the activity here.

Now you have your activity, but no agent uses it. To use your activity, add it to some agent goal activity map. There are also other posibilities of using the activity.

You can also watch [video tutorial](https://youtu.be/EdlAR6O_FWw) that shows how to implement activity.

### Implement your own agents
To implement your own agent, either overide `Agent` class or some existing agent. In your agent, you have to implement:

1 - Constructor, at least the default one

2 - `getDefaultGoal`: this methods is used when the agent hasn't obtained any orders yet. If you don't know what goal should be the default, you can alwazs use `WaitGoal` class.  

TODO - how to use the agent

### Decisions
For test scenarios or simple AI, simple decisions set by goal-activity maps are enough. But for real AI, sometimes a more complicated aprochach is required. In AgentSCAI, these complex decisions are called decisions and are provided by decision module. If you wanna use decisions, you have to:

1 - create decision module: `DecisionModule decisionModule = new DecisionModule();`

2 - register all agents that you want to take decisions to decision module. Register an agent like this: `decisionModule.registerAgentClass(new YourAgent());`

3 - create decision tables map:

    Map<DecisionTablesMapKey, DecisionTable> decisionTablesMap = new HashMap<>();
    TreeMap<Double,DecisionModuleActivity> actionMap = new TreeMap<>();
    actionMap.put(1.0, new YourActivity());
    DecisionTablesMapKey key =  new DecisionTablesMapKey();
    key.addParameter(new GoalParameter(YourGoal.class));
    decisionTablesMap.put(key, new DecisionTable(actionMap));

4 - register decision tables map for agent: `decisionModule.addDecisionTablesMap(YourAgent.class, decisionTablesMap);'

5 - register decision module to GameAPI: `gameAPI.registerModule(decisionModule);`

