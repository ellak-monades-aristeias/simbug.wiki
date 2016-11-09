####Introduction
A game definition file is an xml file containing the structural elements of a game, following the "serious game model". The following sections can be defined: 

*  Configuration
*  PlayerChoiceVariables
*  PlayerStateVariables
*  WorldStateVariables
*  ExternalParameters
*  RandomNumberGenerators
*  InitializeStatesAlgorithm
*  ChoicesToStateAlgorithm

On can validate his/hers game definition file through [this xsd schema](https://github.com/ellak-monades-aristeias/simbug/blob/master/simbug-server/source/main/java/gr/aua/simbug/definition/definition.xsd).

A "hello world" example of a definition file is given [here](https://github.com/ellak-monades-aristeias/simbug/blob/master/example-games/hello-world/definition.xml)

####Configuration
The parameters that are defined for a game. In a programming context they are equivalent to constants. 
Any of those parameter are of type "ParameterType".

####PlayerChoiceVariables
Variables that the players select

####PlayerStateVariables
Variables that are attached to a player but are not directly affected by him. 
They represent the state of any player.
Their semantics are the results of (all) players actions to a specific player. 

####WorldStateVariables
Variables that are attached to the whole game.
Their semantics are the results of (all) players actions to a specific aspect of the game environment. 

####ExternalParameters
External parameters that receive their value through a web service (e.g. a stock market REST API).
This will not be implemented in the current version of SIMBUG RESTful server.

####RandomNumberGenerators
User-defined random number Generators (i.e. one can create a gaussian random number generator).
This will not be implemented in the current version of SIMBUG RESTful server.

####InitializeStatesAlgorithm
This is the initialization algorithm, written in javascript, for giving initial values to player states

####ChoicesToStateAlgorithm
This is the algorithm, written in javascript, defining the feedback loop between the player choices and the state variables (players' and world)
The RESTful server runs this script in the follow steps:

1. It adds to the script namespace
   1. all Configuration parameters in the object CONFIG[**par**], where **par** is the name of the ConfigurationParameter
   2. all PlayerChoiceVariables in the object PLAYER_CHOICE_VARIABLES[**var**][**pl**][**r**] where **var** is the name of the PlayerChoiceVariable, **pl** is the uuid of a player and  **r** is the round number. Thus the algorithm has access to the full history (up to the current turn of the game) of choices of all players
   3. all PlayerStateVariables in the object PLAYER_STATE_VARIABLES[**var**][**pl**][**r**]. Be careful that for the current turn the state variables are not yet defined
   4. all WorldStateVariables in the object WORLD_STATE_VARIABLES[**var**][**pl**][**r**]
   5. a special object called INFO, where 
        1. INFO['num_players'] is the number of players taking part in the game session
        2. INFO['cur_turn'] is an integer giving the current turn count. So for example in the beginning of the game, where nothing has happened, INFO['cur_turn'] = 0. This will be the value until we advance one turn and INFO['cur_turn'] = 1 
        3. INFO['players'][] is an array of the uuid of the Players of the game session. For example, INFO['players'][0] = '5645645-546456', INFO['players'][1] = '8818282-88859', etc.

2. It runs the script

3. It expects that the final statement of the script will be an object named RESULTS[**xx**][**var**][*pl**]. **xx** can take two values: "WorldStateVariables" and "PlayerStateVariables". In both cases, **var** is the name of the variable. If **xx**=="WorldStateVariables" then there is no **pl** dimension. 

4. It reads the RESULTS and update the data layer accordingly


