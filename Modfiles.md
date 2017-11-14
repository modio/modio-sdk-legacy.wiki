# modioAddModfile

```c++
void modioAddModfile(int mod_id, ModioModfileHandler* modfile_handler, void (*callback)(ModioResponse* response, ModioModfile* modfile))
```

API endpoint used: [Add Mod File](https://docs.mod.io/#add-mod-file)

Uploads a file to a corresponding mod.

## Function parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| mod_id | `int` | Mod's unique identifier |
| modfile_handler | `ModioModfileHandler*` | [[ModioModfileHandler]] object containing the data that will be added  |
| callback | `void (*callback)(ModioResponse* response, ModioModfile* modfile)` | Function called once the process finished |

## Callback parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| response | `ModioResponse*` | [[ModioResponse]] object that contains the mod.io response status |
| modfile | `ModioModfile*` | Resulting [[ModioModfile]] object  |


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
modioSetModfilePath(modfile_handler, (char*)"ModExample/modfile/");
modioSetModfileVersion(modfile_handler, (char*)"v1.0.0");
modioSetModfileChangelog(modfile_handler, (char*)"This is a change log, this is a changelog , this is a changelog , this is a changelog , this is a changelog , this is a changelog, this is a changelog , this is a changelog , this is a changelog");
//Optional
modioSetModfileActive(modfile_handler, true);

modioAddModfile(mod_id, modfile_handler, &onModfileAdded);
```

# modioEditModfile

```c++
void modioEditModfile(int mod_id, int modfile_id, ModioModfileHandler* modfile_handler, void (*callback)(ModioResponse* response, int modfile_id))
```

API endpoint used: [Edit Mod File](https://docs.mod.io/#edit-mod-file)

Updates the details of a corresponding modfile. Only the `changelog` and `active` fields are editable. If you want to update another field, you should [add a new modfile](#modioaddmodfile) instead.

## Function parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| mod_id | `int` | Mod's uinique identifier |
| modfile_id | `int` | Modfile's unique identifier |
| modfile_handler | `ModioModfileHandler*` | [[ModioModfileHandler]] object containing the data that will be edited |
| callback | `void (*callback)(ModioResponse* response, int modfile_id)` | Function called once the process finished |

## Callback parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| response | `ModioResponse*` | [[ModioResponse]] object that contains the mod.io response status |
| modfile_id | `int` | Resulting [[ModioModfile]] object |


## Example

```c++
void onModfileEdited(ModioResponse* response, int modfile_id)
{
  if(response->code == 200)
  {
    //Modfile successfully edited
  }
}

[...]

ModioModfileHandler* modfile_handler = new ModioModfileHandler;
modioInitModfileHandler(modfile_handler);
modioSetModfileActive(modfile_handler,false);
modioSetModfileChangelog(modfile_handler,(char*)"Stuff was changed on this mod via the examples.");

modioEditModfile(mod_id, modfile_id, modfile_handler, &onModfileEdited);
```

# modioInstallModfile

```c++
void modioInstallModfile(ModioModfile *modfile, char* destination_path, void (*callback)(ModioResponse* response, char* path))
```

Downloads and decompress a mod file into a provided directory.

## Function parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| modfile | `ModioModfile*` | [[ModioModfile]] object to be downloaded |
| destination_path | `char*` | Directory where the modfile will be installed |
| callback | `void (*callback)(ModioResponse* response, char* path)` | Function called once the process finished |

## Callback parameteres

| Name | Type | Description |
| ---- | ---- | ----------- |
| response | `ModioResponse*` | [[ModioResponse]] object that contains the mod.io response status |
| path | `char*` | Path where the modfile was installed |

## Examples

```c++
void onModfileInstalled(ModioResponse* response, char* path)
{
  if(response->code == 200)
  {
    //Modfile successfully installed
  }
}

[...]

modioInstallModfile(modfile, "mods_directory/example_mod/", &onModfileInstalled);
```

# modioGetModfileState

```c++
int modioGetModfileState(int modfile_id)
```

Returns the current state of the downloads.

## Function parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| modfile_id | int | Modfile unique identifier |

## Possible modfile states

| Name | Value | Description |
| ---- | ---- | ----------- |
| `MODIO_MODFILE_NOT_INSTALLED` | 0 | The modfile is not installed |
| `MODIO_MODFILE_INSTALLED` | 1 | The modfile is installed |
| `MODIO_MODFILE_INSTALLING` | 2 | The modfile is being installed |

# modioGetModfileDownloadPercentage

```c++
double modioGetModfileDownloadPercentage(int modfile_id)
```

Returns the current percentage of the modfile downloaded. Returns -1 if the modfile is not being currently downloaded.

## Function parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| modfile_id | int | Modfile unique identifier |