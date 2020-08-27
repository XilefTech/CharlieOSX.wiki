## Class CharlieOSX
'CharlieOSX' is the head-class of this whole project. In this class all the other methods come together and get initialized correctly.

Params:
|Param 	        |Description|Value-Type	|Standard/Recommended|
|---	        |---	    |---	|---	 |
|configPath   	|path to the config File in the project	                      |String   	|`'config.cfg'`   |
|settingsPath   |path to the settings File on the brick                       |String   	|`'settings.json'`|
|logFilePath   	|path to the folder for the logs, when empty, default to logs |String   	|`''`   	  |


## Class Logger
'Logger' is our custom-made Logger to log data both in the console and to a .log file for analysation of errors.

Params:
|Param 	        |Description|Value-Type	|
|---	        |---	    |---	|
|config   	|the parsed config	                                      |Dictionary   	|
|settings       |the parsed settings                                          |Dictionary   	|
|fileLocation  	|path to the folder for the logs, when empty, default to logs |String   	|


## Class Robot
'Robot' is the class that does all the driving including interpreting number-codes.

Params:
|Param 	        |Description|Value-Type	|
|---	        |---	    |---	|
|config   	|the parsed config	                                      |Dictionary   	|
|settings       |the parsed settings                                          |Dictionary   	|
|brick          |initialized EV3-Brick                                        |EV3-Brick Class	|
|logger  	|initialized logger                                           |Logger Class   	|

## Class UI
'UI' is the class that contains all the user interface stuff for the GUI on the brick display.

Params:
|Param 	        |Description|Value-Type	|
|---	        |---	    |---	|
|config   	|the parsed config	                                      |Dictionary   	|
|settings       |the parsed settings                                          |Dictionary   	|
|brick          |initialized EV3-Brick                                        |EV3-Brick Class	|
|logger  	|initialized logger                                           |Logger Class   	|
|settingsPath   |path to the settings File on the brick                       |String   	|