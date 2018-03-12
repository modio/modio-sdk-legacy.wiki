# Creating Mods and Uploading Modfiles

## Creating a Mod

1. Initialize a [[ModCreator]], which will have the Mod's data.
2. Fill the Mod's data using the [[ModCreator]].
3. Call the function [addMod](Mods#addmod) by sending [[ModCreator]] as a parameter.
4. The callback [Response Code](Response-Codes) should be `201 CREATED`.

## Uploading a Mod

1. Initialize a [[ModEditor]], which will have the Mod's data.
2. Fill the Mod's data to be edited using the [[ModEditor]].
3. Call the function [editMod](Mods#editmod) by sending [[ModEditor]] and the mod's id as a parameters.
4. The callback [Response Code](Response-Codes) should be `200 CREATED`.