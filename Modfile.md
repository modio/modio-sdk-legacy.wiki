# modioAddModfile

```c++
void modioAddModfile(int mod_id, ModioModfileHandler* modfile_handler, void (*callback)(ModioResponse* response, ModioModfile* modfile))
```

API endpoint used: [Add Mod File](https://docs.mod.io/#add-mod-file)

Returns all the tags corresponding a mod.

## Function parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| mod_id | `int` | Mod's unique identifier |
| modfile_handler | `ModioModfileHandler*` | ModioModfileHandler object containing the data that will be  |
| callback | void (*callback)(ModioResponse* response, ModioModfile* modfile) | Function called once the process finished |

## Callback parameters

void (*callback)(ModioResponse* response, ModioModfile* modfile)

| Name | Type | Description |
| ---- | ---- | ----------- |
| response | ModioResponse* |  |
| modfile | ModioModfile |  |


## Example:

```c++
void onModfileAdded(ModioResponse* response, ModioModfile* modfile)
{
  cout<<"Add Modfile Response: "<<response->code<<endl;
  if(response->code == 201)
  {
    //Modfile successfully added
  }
}

[...]

ModioModfileHandler* modfile_handler = new ModioModfileHandler();
modioInitModfileHandler(modfile_handler);
//Required
modioSetModfilePath(modfile_handler, (char*)modfile_path.c_str());
modioSetModfileVersion(modfile_handler, (char*)modfile_version.c_str());
modioSetModfileChangelog(modfile_handler, (char*)modfile_changelog.c_str());
//Optional
modioSetModfileActive(modfile_handler, true);

modioAddModfile(mod_id, modfile_handler, &onModfileAdded);
```