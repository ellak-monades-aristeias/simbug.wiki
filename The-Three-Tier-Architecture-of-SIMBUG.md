![simbug_architecture](https://cloud.githubusercontent.com/assets/13544631/9016385/802dad20-37d9-11e5-9734-c3f99318b96b.png)

### The Business Logic Layer
All the details of the game logic are defined in this layer. Those details are:
1. Who are the players, defined by an unique identification code (e.g. uuid, email, etc.)
2. What are the details of the game structure:
   1. How many turns to finish ?
   2. What is (if any) the time limit for each turn ?
3. Which are the player choices variables
4. ...

### The Data Storage Layer
For any Turn-based serious game, several information should reasonably recorded:
* The values selected by the players on each turn, for the decision variables
* 


### The Presentation Layer
In this layer 