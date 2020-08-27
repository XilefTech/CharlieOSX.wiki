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