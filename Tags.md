# modioGetTags

```c++
void modioGetTags(int mod_id, void (*callback)(ModioResponse* response, int mod_id, ModioTag* tags_array, int tags_array_size))
```

| Name | Type | Description |
| ---- | ---- | ----------- |
| mod_id | `int` | Mod's unique identifier |
| callback | `void (*callback)(ModioResponse* response, int mod_id, ModioTag* tags_array, int tags_array_size)` | Function called once the process finished |

API endpoint: [Browse Mod Tags](https://docs.mod.io/#browse-mod-tags)

Returns all the tags corresponding to the mod with the id provided.

# modioAddTags

```c++
void modioAddTags(int mod_id, char** tags_array, int tags_array_size, void (*callback)(ModioResponse* response, int mod_id, ModioTag* tags_array, int tags_array_size))
```

| Name | Type | Description |
| ---- | ---- | ----------- |
| mod_id | `int` | Mod's unique identifier |
| tags_array | `char**` | Array containing the tags to be added |
| tags_array_size | `int` | The amount of tags to be added |
| callback | `void (*callback)(ModioResponse* response, int mod_id, ModioTag* tags_array, int tags_array_size)` | Function called once the process finished |

API endpoint: [Add Mod Tag](https://docs.mod.io/#add-mod-tag)

Adds one or more tags to a mod. Tags are supplied as a char* array.

# modioDeleteTags

```c++
void modioDeleteTags(int mod_id, char** tags_array, int tags_array_size, void (*callback)(ModioResponse* response, int mod_id, ModioTag* tags_array, int tags_array_size))
```

| Name | Type | Description |
| ---- | ---- | ----------- |
| mod_id | `int` | Mod's unique identifier |
| tags_array | `char**` | Array containing the tags to be deleted |
| tags_array_size | `int` | The amount of tags to be deleted |
| callback | `void (*callback)(ModioResponse* response, int mod_id, ModioTag* tags_array, int tags_array_size)` | Function called once the process finished |

API endpoint: [Delete Mod Tag](https://docs.mod.io/#delete-mod-tag)

Adds one or more tags to a mod. Tags are supplied as a char* array.