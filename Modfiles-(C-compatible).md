# modioAddModfile

```c++
void modioAddModfile(void* object, int mod_id, ModioModfileHandler* modfile_handler, void (*callback)
(void* object, ModioResponse response, const ModioModfile& modfile));
```

C++ wrapper: [[Modfiles#modioaddmodfile]]

API endpoint used: [Add Mod File](https://docs.mod.io/#add-mod-file)

Uploads a file to a corresponding mod.

## Function parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| object          | `void*` | Context parameter. |
| mod_id          | `int` | Mod's unique identifier. |
| modfile_handler | `ModioModfileHandler*` | [[ModioModfileHandler]] object containing the data that will be added. |
| callback        | `void (*callback) (void* object, ModioResponse response, const ModioModfile& modfile)` | Function called once the process finished. |

## Callback parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| object   | `void*` | Context parameter. |
| response | `ModioResponse` | [[ModioResponse]] object that contains the mod.io response status. |
| modfile  | `const modio::Modfile&` | Resulting [[ModioModfile]] object.  |


## Example:

```c++
void onModfileAdded(void* object, ModioResponse response, ModioModfile modfile)
{
  if(response.code == 201)
  {
    //Modfile added successfully
  }
}

[...]

ModioModfileHandler modfile_handler;
modioInitModfileHandler(&modfile_handler);
modioSetModfilePath(&modfile_handler, "ModExample/modfile/");
modioSetModfileVersion(&modfile_handler, "v1.1.0");
modioSetModfileChangelog(&modfile_handler, "This is a change log, this is a changelog , this is a changelog , this is a changelog , this is a changelog , this is a changelog, this is a changelog , this is a changelog , this is a changelog");

modioAddModfile(NULL, mod.id, modfile_handler, &onModfileAdded);
```

# modioEditModfile

```c++
void modioEditModfile(void* object, int mod_id, int modfile_id, ModioModfileHandler* modfile_handler, void (*callback)(void* object, ModioResponse response, const ModioModfile& modfile));
```

C++ wrapper: [[Modfiles#modioeditmodfile]]

API endpoint used: [Edit Mod File](https://docs.mod.io/#edit-mod-file)

Updates the details of a corresponding modfile. Only the `changelog` and `active` fields are editable. If you want to update another field, you should [add a new modfile](#modioaddmodfile) instead.

## Function parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| object          | `void*` | Mod's unique identifier. |
| mod_id          | `int` | Mod's unique identifier. |
| modfile_id      | `int` | Modfile's unique identifier. |
| modfile_handler | `ModioModfileHandler*` | [[ModioModfileHandler]] object containing the data that will be edited. |
| callback   | `void (*callback)(void* object, ModioResponse response, const ModioModfile& modfile)` | Function called once the process finished. |

## Callback parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| object   | `void*` | Mod's unique identifier. |
| response | `ModioResponse` | [[ModioResponse]] object that contains the mod.io response status. |
| modfile  | `const ModioModfile&` | Resulting [[ModioModfile]] object. |

## Example

```c++
void onModfileEdited(void* object, ModioResponse response, ModioModfile modfile)
{
  if(response.code == 200)
  {
    //Modfile edited successfully
  }
}

[...]

ModioModfileHandler modfile_handler;
modioInitModfileHandler(&modfile_handler);
modioSetModfileActive(&modfile_handler,false);
modioSetModfileChangelog(&modfile_handler,(char*)"Stuff was changed on this mod via the examples.");

modioEditModfile(NULL, mod.id, modfile.id, modfile_handler, &onModfileEdited);
```

# modioInstallModfile

```c++
void modioInstallModfile(void* object, u32 modfile_id, char* modfile_download, char* destination_path, void (*callback)(void* object, ModioResponse response, char* path));
```

C++ wrapper: [[Modfiles#modioinstallmodfile]]

Downloads and decompress a mod file into a provided directory.

## Function parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| object           | `void*` | Context parameter. |
| modfile_id       | `int` | [[ModioModfile]] object id. |
| modfile_download | `char*` | Modfile download url. |
| destination_path | `char*` | Directory where the modfile will be installed. |
| callback         | `void (*callback)(void* object, ModioResponse response, char* path)` | Function called once the process finished. |

## Callback parameteres

| Name | Type | Description |
| ---- | ---- | ----------- |
| object   | `void*` | Context parameter. |
| response | `ModioResponse` | [[ModioResponse]] object that contains the mod.io response status. |
| path     | `char*` | Path where the modfile was installed. |

## Examples

```c++
void onModfileInstalled(void* object, ModioResponse response)
{
  if(response.code == 200)
  {
    //Modfile installed successfully
  }
}

[...]

modioInstallModfile(NULL, modfile.id, modfile.download_url, (char*)"mods_directory/mod_example", &onModfileInstalled);
```

# modioGetModfileState

```c++
int modioGetModfileState(int modfile_id);
```

C++ wrapper: [[Modfiles#modiogetmodfilestate]]

Returns the current state of the downloads.

## Function parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| modfile_id | int | Modfile unique identifier. |

## Possible modfile states

| Name | Value | Description |
| ---- | ---- | ----------- |
| `MODIO_MODFILE_NOT_INSTALLED` | 0 | The modfile is not installed. |
| `MODIO_MODFILE_INSTALLED`     | 1 | The modfile is installed. |
| `MODIO_MODFILE_INSTALLING`    | 2 | The modfile is being installed. |

# modioGetModfileDownloadPercentage

```c++
double modioGetModfileDownloadPercentage(int modfile_id);
```

C++ wrapper: [[Modfiles#modiogetmodfiledownloadpercentage]]

Returns the current percentage of the modfile downloaded. Returns -1 if the modfile is not being currently downloaded.

## Function parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| modfile_id | u32 | Modfile unique identifier. |






# modioUninstallModfile

```c++
bool modioUninstallModfile(u32 modfile_id);
```

C++ wrapper: [[Modfiles#uninstallmodfile]]

Removes the locally installed modfile folder.

## Function parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| modfile_id | u32 | Modfile unique identifier. |






# modioGetInstalledModfilesCount

```c++
u32 modioGetInstalledModfilesCount();
```

C++ wrapper: [[Modfiles#getinstalledmodfileids]]

Returns the amount of modfiles installed locally.




# modioGetInstalledModfileId

```c++
u32 modioGetInstalledModfileId(u32 index);
```

C++ wrapper: [[Modfiles#getinstalledmodfileids]]

Returns the modfile id given the index. Use with [modioGetInstalledModfilesCount](Modfiles-(C-compatible)#modioGetInstalledModfilesCount) to know how many modfiles are currently installed.