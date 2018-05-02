# New Chat Commands

* /stats all [page number] - This command display all items crafted by the player's NPCs.  If the list is longer then 5 lines the number of pages will be displayed at the end.  To see the next page of the list enter the number at the end of the command, ex /stats all 2.  Stats can be cleared by use of the reset command, see /stats reset.

* /stats [item] - Displays the number of specified item crafted for the player issuing the command.  Stats can be cleared to 0 by use of the reset command, see /stats reset.

* /stats reset - Clears the stats for the player issuing the command.

* /roster all - Display all jobs in the colony of the player issuing the command.  It also displays how many colonists are doing each job.  This list includes open jobs.

* /roster [job] - Display the job and the number of colonists doing it for the player issuing the command.

* /ulfric [item] [number] - Puts the specified number of item from this mod in player's stockpile
 
* /ulfric all - Puts one of every item from this mod in player's stockpile 

* /hydration - Displays the amount of hydration points in player's stockpile and how much you need each day for your colony.  The daily need of a colonist is configurable, see Configurations.  The hydration value of an item is configuration in the customData of items in the types.json file.  The need to hydrate colonist can be disabled in the the configuration file, see Configuration.

* /transfer [playername] - Sends the item in the last inventory slot (8) of player issuing the command to player specified.  This will transfer the total amount of the item in the slot.

* /online - Shows the name of all players on the server.

* /herald rally - Toggles if Heralds should announce the proximity of monsters.  This announcement will continue to be triggered until no more monsters are within the proximity.

* /herald sunrise - Toggles if Heralds should announce the sunrise.

* /herald sunset - Toggles if Heralds should announce the sunset.

* /Lineupset '[job name]' [Position} - This command allows you to set the top five job types for the colony that will be filled when the /lineup command is used.

* /lineup - This command fills all of the job of the job type specified with the /lineupset.  It will start with the job type in the first position and assign any laborers available.  If no laborers are available colonists will be taken from other jobs to fill these.  Then the next job type is done.  This will continue until all 5 job types are fulfilled or no more colonists are available.  This command is very useful when repopulating a wiped out colony.
