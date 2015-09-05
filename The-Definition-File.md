####Introduction
A game definition file is an xml file containing the structural elements of a game, following the "serious game model". The following sections can be defined: 

*  Configuration
*  PlayerChoiceVariables
*  PlayerStateVariables
*  WorldStateVariables
*  ExternalParameters
*  RandomNumberGenerators
*  ChoicesToStateAlgorithm

On can validate his/hers game definition file through [this xsd schema](https://github.com/ellak-monades-aristeias/simbug/blob/master/java-definitions/src/gr/aua/simbug/definition/definition.xsd).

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

####ChoicesToStateAlgorithm
This is the algorithm, written in javascript, defining the feedback loop between the player choices and the state variables (players' and world)
The RESTful server runs this script in the follow steps:

1. It adds to the script namespace
   1. all Configuration parameters in the object CONFIG[**par**], where **par** is the name of the ConfigurationParameter
   2. all PlayerChoiceVariables in the named array PLAYER_CHOICE_VARIABLES[**var**][**pl**][**r**] where **var** is the name of the PlayerChoiceVariable, **pl** is the uuid of a player and  **r** is the round number. Thus the algorithm has access to the full history (up to the current turn of the game) of choices of all players

2. It adds to the 

#####NUM_PLAYERS()
Number of Players 

#####CUR_TURN()
Function that returns the Current Turn Count 

#####TOTAL_TURNS()
Current Turn Count 

#####AVERAGE()
Function that calculates the average of a player variable over all players

#####MIN(), MAX()
Function that calculates the minimum/maximum of a player variable over all players

#####TURN_WORLD_VALUE(variable_name,turn_count)
Function that return the value of a world variable on a specific turn count. Return zero if the turn count is not yet reached in the game realization.

#####PLAYER_VALUE(player_variable_name,turn_count,player_uuid)
Function that returns the value of a user variable

