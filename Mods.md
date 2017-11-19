# modioGetMods

```c++
void modioGetMods(ModioFilter* filter, void (*callback)(ModioResponse* response, ModioMod* mods, int mods_size))
```

API endpoint used: [Get All Mods](https://docs.mod.io/#get-all-mods)

Browse mods on mod.io, can be filtered using the [[ModioFilter]] handle.

## Function parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| filter  | `ModioFilter*` | [[ModioFilter]] object to be customized |
| callback | `void (*callback)(ModioResponse* response, ModioMod* mods, int mods_size)` | Function called once the process finished |

## Filterable parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| id | `int` | Unique mod identifier |
| game | `int` | Unique game identifier |
| submitted_by | `int` | Unique user identifier |
| price | `double` | Sale price if applicable, in USD |
| datereg | `int` | Unix timestamp of date registered |
| dateup | `int` | Unix timestamp of date last updated |
| homepage | `char*` | Mod homepage URL |
| name | `char*` | Name of the mod |
| nameid | `char*` | Unique SEO-friendly mod uri |
| summary | `char*` | Brief summary of the mod |
| description | `char*` | Description of the mod |
| metadata | `char*` | Metadata for the mod |
| url | `char*` | Official website url for the mod |
| modfile | `int` | Modfile unique identifier |
| tags_array | `ModioTag*` | [[ModioTag]] object containing tags data |
| tags_array_size | `int` | Size of the tags_array |
| tags |  |  |
| downloads |  |  |
| subscribers |  |  |
| ratings |  |  |

## Callback parameters

ModioResponse* response, ModioMod* mods, int mods_size)

| Name | Type | Description |
| ---- | ---- | ----------- |
| response | `ModioResponse*` | [[ModioResponse]] object that contains the mod.io response status |
| mods | `ModioMod*` | Array containing the returned mods |
| mods_size | `int` | Number of mods returned |

## Example

```c++
void onModsGet(ModioResponse* response, ModioMod* mods, int mods_size)
{
  if(response->code == 200)
  {
    //Mod data successfully retrieved
  }
}

[...]

ModioFilter* filter = new ModioFilter;
modioInitFilter(filter);
modioSetFilterLimit(filter,3);
modioAddFilterLikeField(filter, (char*)"name", (char*)"Example Mod");
modioAddFilterLikeField(filter, (char*)"description", (char*)"This mod description was added via the SDK examples. This mod description was added via the SDK examples.");

modioGetMods(filter, &onModsGet);
```

# modioAddMod

```c++
void modioAddMod(ModioModHandler* mod_handler, void (*callback)(ModioResponse* response, ModioMod* mod))
```

API endpoint used: [Add Mod](https://docs.mod.io/#add-mod)

Adds a new Mod to mod.io. Use the [[ModioModHandler]] to set the mods fields before uploading.

## Function parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| mod_handler  | `ModioModHandler*` | [[ModioModHandler]] object containing the data that will be added |
| callback | `void (*callback)(ModioResponse* response, ModioMod* mod)` | Function called once the process finished |

## Calback parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| response | `ModioResponse*` | [[ModioResponse]] object that contains the mod.io response status |
| mod | `ModioMod*` | Resulting [[ModioMod]] object |

## Example

```c++
void onModAdded(ModioResponse* response, ModioMod* mod)
{
  if(response->code == 201)
  {
    //Mod successfully added
  }
}

[...]

ModioModHandler* mod_handler = new ModioModHandler;
modioInitModHandler(mod_handler);
//Required fields
modioSetLogoPath(mod_handler, (char*)"ModExample/logo.png");
modioSetName(mod_handler, (char*)"Example Mod Test30");
modioSetHomepage(mod_handler, (char*)"http://www.webpage.com");
modioSetSummary(mod_handler, (char*)"Mod added via the SDK examples. Mod added via the SDK examples. Mod added via the SDK examples. Mod added via the SDK examples. Mod added via the SDK examples. Mod added via the SDK examples.");
modioAddTag(mod_handler, (char*)"Easy");
modioAddTag(mod_handler, (char*)"Medium");
//Optional fields
modioSetPrice(mod_handler, 1.99);
modioSetStock(mod_handler, 25);
modioSetDescription(mod_handler, (char*)"This mod description was added via the SDK examples. This mod description was added via the SDK examples.");
modioSetMetadata(mod_handler, (char*)"Optional metadata");
//setNameid(mod_handler, "my-example-mod"); //Name id must be unique
//setModfile(mod_handler, int modfile); //Modfile should exist

modioAddMod(mod_handler, &onModAdded);
```

# modioEditMod

```c++
void modioEditMod(int mod_id, ModioModHandler* mod_handler, void (*callback)(ModioResponse* response, ModioMod* mod))
```

API endpoint used: [Edit Mod](https://docs.mod.io/#edit-mod)

Updates the details of a corresponding mod. TODO explain the media functions

## Function parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| mod_id | `int` | Mod's unique identifier |
| mod_handler | `ModioModHandler*` | [[ModioModHandler]] object containing the data that will be edited |
| callback | `void (*callback)(ModioResponse* response, ModioMod* mod)` | Function called once the process finished |

## Callback parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| response | `ModioResponse*` | [[ModioResponse]] object that contains the mod.io response status |
| mod | `ModioMod*` | Resulting [[ModioMod]] object |

## Example

```c++
void onModEdited(ModioResponse* response, ModioMod* mod)
{
  if(response->code == 200)
  {
    //Mod edited successfully
  }
}

[...]

ModioModHandler* mod_handler = new ModioModHandler;
modioInitModHandler(mod_handler);
//Required fields
modioSetLogoPath(mod_handler, (char*)"ModExample/logo.png");
modioSetName(mod_handler, (char*)"Update Example");
modioSetHomepage(mod_handler, (char*)"http://www.updated.com");
modioSetSummary(mod_handler, (char*)"Mod updated via the SDK examples. Mod updated via the SDK examples. Mod updated via the SDK examples. Mod updated via the SDK examples. Mod updated via the SDK examples. Mod updated via the SDK examples.");
modioAddTag(mod_handler, (char*)"Easy");
//Optional fields
modioSetPrice(mod_handler, 2.99);
//setStock(mod_handler, 50);//The developer should allow mods to control mod supply and scarcity
modioSetDescription(mod_handler, (char*)"This mod description was updated via the SDK examples. This mod description was updated via the SDK examples.");
modioSetMetadata(mod_handler, (char*)"Optional updated metadata");
//setNameid(mod_handler, "my-example-mod"); //Name id must be unique
//setModfile(mod_handler, int modfile); //Modfile should exist

modioEditMod(mod_id, mod_handler, &onModEdited);
```

# modioDeleteMod

```c++
void modioDeleteMod(int mod_id, void (*callback)(ModioResponse* response, ModioMod* mod))
```

API endpoint used: [Delete Mod](https://docs.mod.io/#delete-mod)

Deletes a mod profile.

## Function parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| mod_id | `int` | Mod's unique identifier |
| callback | `void (*callback)(ModioResponse* response, ModioMod* mod)` | Function called once the process finished |

## Callback parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| response | `ModioResponse*` | [[ModioResponse]] object that contains the mod.io response status |
| mod | `ModioMod*` | Resulting [[ModioMod]] object |

## Example

```c++
void onModDeleted(ModioResponse* response, ModioMod* mod)
{
  if(response->code == 204)
  {
    //Mod deleted successfully
  }
}

[...]

modioDeleteMod(mods_id, &onModDeleted);
```

# modioSetUserModVote

```c++
void modioSetUserModVote(int mod_id, bool vote_up, void (*callback)(ModioResponse* response, int mod_id))
```

API endpoint used: [Add Mod Rating](https://docs.mod.io/#add-mod-rating)

Submit a positive or negative rating for a mod, equivalent of thumps up and thumps down.

## Function parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| mod_id | `int` | Mod's unique identifier |
| vote_up | `bool` | Vote up if `true` or down if `false` |
| callback | `void (*callback)(ModioResponse* response, int mod_id)` | Function called once the process finished |

## Callback parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| response | `ModioResponse*` | [[ModioResponse]] object that contains the mod.io response status |
| mod_id | `int` | Mod's unique identifier |

## Example

```c++
void onSetUserModVote(ModioResponse* response, int mod_id)
{
  if(response->code == 201)
  {
    //Vote set successfully
  }
}

[...]

modioSetUserModVote(mod_id, true, &onSetUserModVote);
```