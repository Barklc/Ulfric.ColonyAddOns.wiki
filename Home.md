# **Welcome to the Ulfric.ColonyAddOns wiki!** 

125 New blocks with 2 New Mine-able Blocks, 3 New Crates , 5 New Workbenches and Top and bottom slabs for most of the new blocks.

## New Blocks that spawn in the world

    Water Source
    Raw Marble

## New Research Items

    Advanced Agriculture - Unlocks Advanced Agriculture Workbench and fertilizer recipes (1 Level)
    Advanced Merchant - Unlocks new recipes to be purchased in store (1 Level)
    Advanced Stone Masonary - Unlocks Advanced Stone Masonary Workbench and new stone recipes (1 Level)
    Carpentry - Unlocks Carpentry Workbench and new work recipes (1 Level)
    Carpentry - Unlocks Carpentry Workbench (1 Level)
    Herald - Unlocks Herald Stand (1 Level)

## New Jobs

    Fletchery - Allows production of arrows and bolts
    AdvancedCarpentry - Production of the new wood blocks added by mod
    AdvancedStoneMasonary - Production of the new stone blocks added by mod
    AdvancedAgriculture - Production of fertilizer and decoration blocks with plants 
    Herald - Bugles at sunrise and sunset.  Played at the player so you do not have to be near the Herald to hear it.

## New Game Mechanics

    Added new mineable blocks to terrain generator for new worlds
    Added the Colonists need to consume water.  Not enough water will cause colonists to die.
    Added hand picking berry bushes (thanks to JBurlison/ColonySettlers)
    Added 10 Water Buckets in players stockpile on initial login
    Added the tracking of items crafted and the numbers per player (see /stats Chat Command)

## Configuration

     Added Configuration file to control features of the mod at the server level
         AllowDehydration defaults to true
         HydrationValuePerColonists defaults to 5.0f

         AllowHandPickingBerryBushes defaults to true
         NumberOfBerriesPerPick defaults to 2;
         ChanceOfBerriesPerPick defaults to .50f

         HeraldWarningDistance defaults to 20;

         EnableStatisticCollection defaults to true

         EndableTrades defaults to true (thanks to JBurlison/ColonyCommandsMod forked from Scarabol/ColonyCommandsMod)
    
    Player controlled configuration settings

        EnableHeraldAnnouncingSunrise defaults to true
        EnableHeraldAnnouncingSunset defaults to true
        EnableHeraldWarning defaults to true


## Added the ability to update existing items

    New textures for Temperate Logs and Leaves and Taiga Logs and Leaves
    New rotatable horizontal Temperate and Taiga logs
    Horizontal logs can be crafted in the player inventory and converted to standard logs and back
    New real grass textures for Temperate, Taiga, Savanna and Rain forest 



## New Chat Commands

        /stats all <page number> - Display a list of all items crafted for the player issuing the command and how many of each have been crafted since the last "/stats reset".
        /stats <item> - Displays the number of given item crafted for the player issuing the command and how many of the item has been crafted since the last "/stats reset".
        /stats reset - Resets the stats for the player issuing the command.
        /roster all - Display all jobs in the colony of the player issuing the command and how many colonists are doing them.
        /roster <job> - Display the job and the number of colonists doing it for the player issuing the command.
        /roster jobs - Display all the jobs types in the colony the player issuing the command.
        /ulfric <item> <number> - Puts the specified number of item from this mod in stockpile 
        /ulfric all - Puts one of every item from this mod in stockpile 
        /hydration - Displays the amount of hydration points in your stockpile and how much you need each day for your colony

