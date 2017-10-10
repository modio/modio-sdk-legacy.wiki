# getMods

```c++
void modio::getMods(Filter* filter, function< void(int response_code, string message, vector<Mod*> mods) > callback);
```

| Name | Type | Description |
| ---- | ---- | ----------- |
| filter | Filter* | [[Filter handle|Filtering]] |
| callback | function< void(int response_code, string message, vector<[[Mod|Data Structures#class mod]]*> mods) > | Function called once the process finished |

**Example:**

```c++
void onModsGet(int response_code, vector<modio::Mod*> mods)
{
  if(response_code == 200)
  {
    //Mod data retrieved on the mods std::vector
  }
}

[...]

modio::Filter* filter = new modio::Filter;
modio::addFilterLikeField(filter, "name", "The world of *");
modio::setFilterLimit(filter, 5);
modio::getMods(filter, &onModsGet);
```

# downloadModLogoThumbnail

```c++
void downloadModLogoThumbnail(Mod *mod, function< void(int response_code, string message, Mod* mod, string path) > callback);
```

| Name | Type | Description |
| ---- | ---- | ----------- |
| mod | [[Mod|Data Structures#class mod]]* |  |
| callback | function< void(int response_code, string message, [[Mod|Data Structures#class mod]]* mod, string path) > |  |

# installMod

```c++
void installMod(Mod *mod, string destination_path, function< void(int response_code, string message, Mod* mod, string path) > callback);
```

| Name | Type | Description |
| ---- | ---- | ----------- |
| mod | [[Mod|Data Structures#class mod]]* |  |
| destination_path | string |  |
| callback | function< void(int response_code, string message, [[Mod|Data Structures#class mod]]* mod, string path) > |  |