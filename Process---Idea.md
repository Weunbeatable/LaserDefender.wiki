**# Meteor logic is broken down into separate scripts**
**## The Meteor Spawner**: - its main purpose is to handle the logic of creating meteors that will be launched during the game, 
holding template sprites that will be used for the different levels of each meteor. 
Timing the creation of a new Meteor, 
The type of meteor to spawn (meteors that contain Utility items vs meteors that contain healing items). 
Holding the dictionary values that are used for the meteor levels. 

**## The Meteor Logic**: - This scripts purpose handles all the logic of a meteor during gameplay 
sounds and effects to play when a meteor is hit, 
Visuals, damage levels and events to be triggered when a meteor is destroyed (spawning in survival items). 
Meteor movement. 

This logic then flows into the next set of scripts that handle Drops
Drops are classified as interactables and are handled similarly as meteors
**## Interactable Spawner**: -
 split mainly by the meteor type 
Drops can range from health to shields to even points and is structured in a manner that allows for easy addition of new types (weapon upgrades, extra ammo etc). The level of the interactable is also sorted in the spawner. 

**## Interactable Logic**: - This determines how interactable that are spawned in will function, visual, movement, interaction with player and other  ships in the area etc. 

A break down of these scripts can be seen in further pages. 