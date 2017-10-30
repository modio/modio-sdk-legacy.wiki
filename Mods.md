# getMods

```c++
void getMods(ModioFilter* filter, void (*callback)(int response_code, char* message, ModioMod* mods, int mods_size))
```

| Name | Type | Description |
| ---- | ---- | ----------- |
| filter  | ModioFilter\* | Filter handle, see [[Filtering]] |
| callback | void (\*callback)(<a href="/DBolical/modioSDK/wiki/Data-Structures#struct-modioresponse-todo">ModioResponse</a>, ModioMod\* mods, int mods_size) | Function called once the process finished |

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

# downloadModLogoThumbnail TODO

```c++
void downloadModLogoThumbnail(Mod *mod, function< void(int response_code, string message, Mod* mod, string path) > callback);
```

| Name | Type | Description |
| ---- | ---- | ----------- |
| mod | [[Mod|Data Structures#class mod]]* |  |
| callback | function< void(int response_code, string message, [[Mod|Data Structures#class mod]]* mod, string path) > |  |

# installMod TODO

```c++
void installMod(Mod *mod, string destination_path, function< void(int response_code, string message, Mod* mod, string path) > callback);
```

| Name | Type | Description |
| ---- | ---- | ----------- |
| mod | [[Mod|Data Structures#class mod]]* |  |
| destination_path | string |  |
| callback | function< void(int response_code, string message, [[Mod|Data Structures#class mod]]* mod, string path) > |  |