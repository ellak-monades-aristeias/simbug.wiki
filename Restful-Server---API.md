####/initGAME/UUID_of_GAME
POST variables: 
* players[], array of uuids
* definition file (xml)


####/advanceTurn/UUID_of_GAME

####/submitChoices/UUID_of_GAME
POST variables:
* JSON string {player_uuid: array[choice_variable_name: value]}
Returns:
* "ok"

####/getWorldState/UUID_of_GAME
Returns:
* JSON string of world variables {world_state_variable_name: value]}

####/getPlayerState/UUID_of_GAME/UUID_of_PLAYER
Returns:
* JSON string of world variables {user_state_variable_name: value]}