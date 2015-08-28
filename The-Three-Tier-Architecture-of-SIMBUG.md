![simbug_architecture](https://cloud.githubusercontent.com/assets/13544631/9016385/802dad20-37d9-11e5-9734-c3f99318b96b.png)

### The Business Logic Layer
All the details of the game logic are defined in this layer. Those details are:

1. Who are the players, defined by an unique identification code (e.g. uuid, email, etc.)
2. What are the details of the game structure:
  1. How many turns to finish ?
  2. What is (if any) the time limit for each turn ?
3. Which are the players-choice-variables
4. Which are the players-state-variables
5. Which are the world-state-variables
6. Which are the external-data and their retrieval methods
7. Which are the configuration-data and their values
8. Which are the random-number-generators
9. Which is the advance-turn-algorithm of the game

### The Data Storage Layer
For any Turn-based serious game, several information should reasonably recorded:
* The values selected by the players on each turn, for the decision variables
* 


### The Presentation Layer
In this layer 