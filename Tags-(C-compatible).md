# modioGetTags

```c++
void modioGetTags(void* object, int mod_id, void (*callback)(void* object, ModioResponse response, int mod_id, ModioTag* tags_array, int tags_array_size));
```

Wrapped by: [[Tags#modiogettags]]

# modioAddTags

```c++
void modioAddTags(void* object, int mod_id, char** tags_array, int tags_array_size, void (*callback)(void* object, ModioResponse response, int mod_id, ModioTag* tags_array, int tags_array_size));
```

Wrapped by: [[Tags#modioaddtags]]

# modioDeleteTags

```c++
void modioDeleteTags(void* object, int mod_id, char** tags_array, int tags_array_size, void (*callback)(void* object, ModioResponse response, int mod_id, ModioTag* tags_array, int tags_array_size));
```

Wrapped by: [[Tags#modiodeletetags]]