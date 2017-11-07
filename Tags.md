# modioGetTags

```c++
void modioGetTags(int mod_id, void (*callback)(ModioResponse* response, int mod_id, ModioTag* tags_array, int tags_array_size))
```

API endpoint: [Browse Mod Tags](https://docs.mod.io/#browse-mod-tags)

Returns all the tags corresponding to the mod with the id provided.

# modioAddTags

```c++
void modioAddTags(int mod_id, char** tags_array, int tags_array_size, void (*callback)(ModioResponse* response, int mod_id, ModioTag* tags_array, int tags_array_size))
```

API endpoint: [Add Mod Tag](https://docs.mod.io/#add-mod-tag)

Adds one or more tags to a mod. Tags are supplied as an array of char*.

# modioDeleteTags

```c++
void modioDeleteTags(int mod_id, char** tags_array, int tags_array_size, void (*callback)(ModioResponse* response, int mod_id, ModioTag* tags_array, int tags_array_size))
```

API endpoint: [Delete Mod Tag](https://docs.mod.io/#delete-mod-tag)

Adds one or more tags to a mod. Tags are supplied as an array of char*.