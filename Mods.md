# modioGetMods

```c++
void modioGetMods(ModioFilter* filter, void (*callback)(ModioResponse* response, ModioMod* mods, int mods_size))
```

| Name | Type | Description |
| ---- | ---- | ----------- |
| filter  | ModioFilter\* | Filter handle, see [[Filtering]] |
| callback | void (\*callback)(<a href="/DBolical/modioSDK/wiki/Data-Structures#struct-modioresponse">ModioResponse</a>\* response, ModioMod\* mods, int mods_size) | Function called once the process finished |

**Example:**

```c++
void onModsGet(int response_code, char* message, ModioMod* mods, int mods_size)
{
  if(response_code == 200)
  {
    //Mod data retrieved on the mods std::vector
  }
}

[...]

ModioFilter* filter = new ModioFilter;
modioSetFilterLimit(filter, 5);
modioGetMods(filter, &onModsGet);
```

# modioAddMod

```c++
void modioAddMod(ModioModHandler* mod_handler, void (*callback)(ModioResponse* response, ModioMod* mod))
```

| Name | Type | Description |
| ---- | ---- | ----------- |
| mod_handler  | ModioModHandler\* |  |
| callback | void (\*callback)(<a href="/DBolical/modioSDK/wiki/Data-Structures#struct-modioresponse">ModioResponse</a>\* response, ModioMod\* mod) | Function called once the process finished |

**Example:**

```c++
TODO CALLBACK

[...]

TODO CALL
```

# modioEditMod

```c++
void modioEditMod(ModioMod* mod, ModioModHandler* mod_handler, void (*callback)(ModioResponse* response, ModioMod* mod));
```

| Name | Type | Description |
| ---- | ---- | ----------- |
| mod | ModioMod\* |  |
| mod_handler | ModioModHandler\* | |
| callback | void (\*callback)(ModioResponse\* response, ModioMod\* mod) | |

**Example:**

```c++
TODO CALLBACK

[...]

TODO CALL
```

# modioDeleteMod

```c++
void modioDeleteMod(ModioMod* mod, void (*callback)(ModioResponse* response, ModioMod* mod))
```

| Name | Type | Description |
| ---- | ---- | ----------- |
| mod | ModioMod\* |  |
| callback | void (\*callback)(ModioResponse\* response, ModioMod\* mod) | |

**Example:**

```c++
TODO CALLBACK

[...]

TODO CALL
```