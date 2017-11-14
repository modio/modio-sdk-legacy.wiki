# modioGetTags

```c++
void modioGetTags(int mod_id, void (*callback)(ModioResponse* response, int mod_id, ModioTag* tags_array, int tags_array_size))
```

API endpoint used: [Get All Mod Tags](https://docs.mod.io/#get-all-mod-tags)

Returns all the tags corresponding a mod.
TODO: Apply filters

## Function parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| mod_id | `int` | Mod's unique identifier |
| callback | `void (*callback)(ModioResponse* response, int mod_id, ModioTag* tags_array, int tags_array_size)` | Function called once the process finished |

## Callback parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| response | `ModioResponse*` | [[ModioResponse]] object that contains the mod.io response status |
| mod_id | `int` | Mod's unique identifier |
| tags_array | `ModioTag*` | Array containing the [[ModioTag]] objects returned |
| tags_array_size | `int` | The number of tags returned |

## Example

```c++
void onTagsGet(ModioResponse* response, int mod_id, ModioTag* tags_array, int tags_array_size)
{
  if(response->code == 200)
  {
    //The tags can be browsed on the tags_array
  }
}

[...]

modioGetTags(mod_id, &onTagsGet);
```

# modioAddTags

```c++
void modioAddTags(int mod_id, char** tags_array, int tags_array_size, void (*callback)(ModioResponse* response, int mod_id, ModioTag* tags_array, int tags_array_size))
```

API endpoint used: [Add Mod Tag](https://docs.mod.io/#add-mod-tag)

Adds one or more tags to a mod. Tags are supplied as a char* array.

## Function parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| mod_id | `int` | Mod's unique identifier |
| tags_array | `char**` | Array containing the tags to be added |
| tags_array_size | `int` | The number of tags to be added |
| callback | `void (*callback)(ModioResponse* response, int mod_id, ModioTag* tags_array, int tags_array_size)` | Function called once the process finished |

## Callback parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| response | `ModioResponse*` | [[ModioResponse]] object that contains the mod.io response status |
| mod_id | `int` | Mod's unique identifier |
| tags_array | `ModioTag*` | Array containing the resulting [[ModioTag]] objects |
| tags_array_size | `int` | The number of tags returned |

## Example

```c++

void onTagsAdded(ModioResponse* response, int mod_id, ModioTag* tags_array, int tags_array_size)
{
  if(response->code == 201)
  {
    //Tags successfully added
  }
}

[...]

char** tags_array = new char*[2];
for(int i=0; i<2; i++)
  tags_array[i] = new char[50];
strcpy(tags_array[0],"Map");
strcpy(tags_array[1],"Medium");
int tags_array_size = 2;

modioAddTags(mod_id, tags_array, tags_array_size, &onTagsAdded);

```

# modioDeleteTags

```c++
void modioDeleteTags(int mod_id, char** tags_array, int tags_array_size, void (*callback)(ModioResponse* response, int mod_id, ModioTag* tags_array, int tags_array_size))
```

API endpoint used: [Delete Mod Tag](https://docs.mod.io/#delete-mod-tag)

Deletes one or more tags to a mod. Tags are supplied as a char* array.

## Function parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| mod_id | `int` | Mod's unique identifier |
| tags_array | `char**` | Array containing the tags to be deleted |
| tags_array_size | `int` | The number of tags to be deleted |
| callback | `void (*callback)(ModioResponse* response, int mod_id, ModioTag* tags_array, int tags_array_size)` | Function called once the process finished |

## Callback parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| response | `ModioResponse*` | [[ModioResponse]] object that contains the mod.io response status |
| mod_id | `int` | Mod's unique identifier |
| tags_array | `ModioTag*` | Array containing the resulting [[ModioTag]] objects |
| tags_array_size | `int` | The number of tags returned |

## Example

```c++
void onTagsDeleted(ModioResponse* response, int mod_id, ModioTag* tags_array, int tags_array_size)
{
  if(response->code == 204)
  {
    //Tags successfully deleted
  }
}

[...]

char** tags_array = new char*[2];
for(int i=0; i<2; i++)
  tags_array[i] = new char[50];
strcpy(tags_array[0],"Map");
strcpy(tags_array[1],"Medium");
int tags_array_size = 2;

modioDeleteTags(global_mod->id, tags_array, tags_array_size, &onTagsDeleted);
```