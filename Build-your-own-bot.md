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
* Decision module 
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

### Change decisions
The first thing to try should be changing some decisions
## Create your own strategy
## Implement your custom units
## Other Options
### Learning
