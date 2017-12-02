# modioGetMods

```c++
void modioGetMods(void* object, ModioFilter* filter, void (*callback)(void* object, ModioResponse response, ModioMod* mods, int mods_size));
```

Wrapped by: [[Mods#modiogetmods]]

# modioAddMod

```c++
void MODIO_DLL modioAddMod(void* object, ModioModHandler* mod_handler, void (*callback)(void* object, ModioResponse response, ModioMod* mod));
```

Wrapped by: [[Mods#modioaddmod]]

# modioEditMod

```c++
void MODIO_DLL modioEditMod(void* object, int mod_id, ModioModHandler* mod_handler, void (*callback)(void* object, ModioResponse response, ModioMod* mod));
```

Wrapped by: [[Mods#modioeditmod]]

# modioDeleteMod

```c++
void MODIO_DLL modioDeleteMod(void* object, int mod_id, void (*callback)(void* object, ModioResponse response, int mod_id));
```

Wrapped by: [[Mods#modiodeletemod]]

# modioSetUserModVote

```c++
void MODIO_DLL modioSetUserModVote(void* object, int mod_id, bool vote_up, void (*callback)(void* object, ModioResponse response, int mod_id));
```

Wrapped by: TODO

# modioSubscribeMod

```c++
void MODIO_DLL modioSubscribeMod(void* object, int mod_id, void (*callback)(void* object, ModioResponse response, int mod_id));
```

Wrapped by: TODO

# modioUnsubscribeMod

```c++
void MODIO_DLL modioUnsubscribeMod(void* object, int mod_id, void (*callback)(void* object, ModioResponse response, int mod_id));
```

Wrapped by: TODO