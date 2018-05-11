# **Welcome to the Ulfric.ColonyAddOns wiki!** 

229 New blocks with 2 New Mine-able Blocks, 3 New Crates , 5 New Workbenches and Top and bottom slabs for most of the new blocks.

## New Blocks that spawn in the world

* Water Source
* Raw Marble

## New Research Items

* Advanced Agriculture - Unlocks Advanced Agriculture Workbench and fertilizer recipes (1 Level)
* Advanced Merchant - Unlocks new recipes to be purchased in store (1 Level)
* Advanced Stone Masonary - Unlocks Advanced Stone Masonary Workbench and new stone recipes (1 Level)
* Carpentry - Unlocks Carpentry Workbench and new work recipes (1 Level)
* Herald - Unlocks Herald Stand (1 Level)
* Fletchery - Unlocks Fletchery Workbench (1 Level)

## New Jobs

* Fletchery - Allows production of arrows and bolts
* AdvancedCarpentry - Production of the new wood blocks added by mod
* AdvancedStoneMasonary - Production of the new stone blocks added by mod
* AdvancedAgriculture - Production of fertilized blocks and decoration blocks with plants 
* Herald - Bugles at sunrise and sunset.  Played at the player so you do not have to be near the Herald to hear it.
* Militia - Are called by the herald once per day when zombies get close to it.  General colonists become Militia slingers with low distance for 6hr in game.
* Apple Farmer - This 7x7 area job plants apple trees and then harvests the apples when ready.

## New Game Mechanics

* Added fertilized value to blocks that allow greater yields from the farmers.
* Added new mineable blocks to terrain generator for new worlds
* Added the Colonists need to consume water.  Not enough water will cause colonists to die.
* Added hand picking berry bushes (thanks to JBurlison/ColonySettlers)
* Added 10 Water Buckets in players stockpile on initial login
* Added the tracking of items crafted and the numbers per player (see /stats Chat Command)
* Added a Player Pick which when placed in the player inventory and highlighted will allow players to mine resources without removing the block (same as miners) but it takes twice as long and the pick has a limited durability
* Herald will now call Militia to his aid then zombies get within 10 squares and are in line of site.
* Dark Stone when mined give you Dark Stone instead of Stone Bricks.  These can be made in the Crafters table.
* Taiga Trees drop Taiga saplings instead of Temperate Saplings

## Configuration

### Added Configuration file to control features of the mod at the server level

* AllowDehydration - Defaults to true and controls the need of colonists to have water and player access to the hydration chat command
* HydrationValuePerColonists - Defaults to 5.0f and represents the amount of hydration each colonists needs each day
* AllowHandPickingBerryBushes - Defaults to true and allows players to left click on berry bushes and get berries
* NumberOfBerriesPerPick - Defaults to 2 and sets the number of berries returned with each successful pick
* ChanceOfBerriesPerPick - Defaults to .50f and is the percentage change of getting berries with each pick
* HeraldWarningDistance - Defaults to 20 and represents the radius around a herald in which he will trumpet the presents of Zombies
* EnableStatisticCollection - Defaults to true and controls the player's access to the stats chat command
* EndableTransfers - Defaults to true and controls player's access to the transfer chat command
* EnableMiningWithPick - Defaults to true and controls if the Player Pick will gather resources without destroying the block
* PlayerPickDuribilityDefault - Defaults to 25 and tells the number of hits before the pick breaks
* PlayerPickCoolDownMultiplier - Defaults to 2 and is used to control the cooldown time (block destruction time multiplied by this) on the player pick

### Player controlled configuration settings

* EnableHeraldAnnouncingSunrise - Defaults to true and tells your Heralds to announce sunrise
* EnableHeraldAnnouncingSunset - Defaults to true and tells your Heralds to announce sunset
* EnableHeraldWarning - Defaults to true and tells your Heralds to announce when zombies get within the warning distance of the Herald


## Updating Existing Items

* New textures for Temperate Logs and Leaves and Taiga Logs and Leaves
* New rotatable horizontal Temperate and Taiga logs
* Horizontal logs can be crafted in the player inventory and converted to standard logs and back
* New real grass textures for Temperate, Taiga, Savanna and Rain forest 



## New Chat Commands

* /stats all <page number> - Display a list of all items crafted for the player issuing the command and how many of each have been crafted since the last "/stats reset".
* /stats <item> - Displays the number of given item crafted for the player issuing the command and how many of the item has been crafted since the last "/stats reset".
* /stats reset - Resets the stats for the player issuing the command.
* /roster all - Display all jobs in the colony of the player issuing the command and how many colonists are doing them.
* /roster <job> - Display the job and the number of colonists doing it for the player issuing the command.
* /roster jobs - Display all the jobs types in the colony the player issuing the command.
* /ulfric <item> <number> - Puts the specified number of item from this mod in stockpile 
* /ulfric all - Puts one of every item from this mod in stockpile 
* /hydration - Displays the amount of hydration points in your stockpile and how much you need each day for your colony
* /transfer <playername> - Sends the item(s) in the last inventory slot (8) to player specified
* /online - Shows the name of all players on the server
* /herald rally - Toggles if Heralds should announce the proximity of monsters
* /herald sunrise - Toggles if Heralds should announce the sunrise
* /herald sunset - Toggles if Heralds should announce the sunset
* /lineupset '<job name>' <position> - Allows you the set the top 5 job types to be filled when the /lineup command is used
* /lineup - Causes the jobs type specified by the lineupset command to all be filled.  Colonists will be removed from other jobs to fill these.
