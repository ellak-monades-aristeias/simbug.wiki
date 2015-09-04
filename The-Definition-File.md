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

###ChoicesToStateAlgorithm
This is the algorithm defining the feedback loop between the player choices and their state and the state of the world
The algorithm is written in a javascript-like syntax.
It contains two parts:
* the world state update that is run once
* the players state updates, run for every user
