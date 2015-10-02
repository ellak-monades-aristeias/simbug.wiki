####/initGameSession/UUID_of_GAME_SESSION
POST variables: 
* players[], array of uuids
* definition file (xml)
Returns: JSON Array {status: ['OK', 'ERROR'], errorMessage: 'string'}


####/advanceTurn/UUID_of_GAME_SESSION
Returns: JSON Array {status: ['OK', 'ERROR'], errorMessage: 'string'}

####/submitChoices/UUID_of_GAME_SESSION
POST variables:
* JSON string {player_uuid: array[choice_variable_name: value]}
Returns: JSON Array {status: ['OK', 'ERROR'], errorMessage: 'string'}

####/getWorldState/UUID_of_GAME_SESSION
Returns:
* JSON string of world variables {world_state_variable_name: value]}

####/getPlayerState/UUID_of_GAME_SESSION/UUID_of_PLAYER
Returns:
* JSON string of world variables {user_state_variable_name: value]}