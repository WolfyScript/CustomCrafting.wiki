Allows executing commands when a craft is completed. You can run commands inside the console or let the player run the command.  

You can use player dependent placeholders to for example display the player name, etc.
* If you have PlaceholderAPI installed, you must use PAPI placeholders inside the commands 
* If PAPI is not available, you can use the `%player%` placeholder to use the player name.
```json
{
    "key" : "customcrafting:command",
    "outer_radius" : [ 0.0, 0.0, 0.0 ],
    "inner_radius" : [ 0.0, 0.0, 0.0 ],
    "consoleCommands" : [ "say hi %player%", "effect give %player% minecraft:strength 100 100" ],
    "playerCommands" : [ ],
    "nearPlayer" : true,
    "nearWorkstation" : true
}
```
`outer and inner radius`: Configure the area where to look for players to run the command on.<br>
`consoleCommands`: Commands that are executed in the console.<br>
`playerCommands`: Commands that are executed by the player.<br>
`nearPlayer`: Runs the commands for all players in the configured area around the player that caused the execution.<br>
`nearWorkstation`: Runs the commands for all players in the configured area around the workstation (furnace, etc.) that caused the execution.