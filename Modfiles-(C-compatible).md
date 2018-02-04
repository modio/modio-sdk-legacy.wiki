# modioGetModfile

```c++
void modioGetModfile(void* object, u32 mod_id, u32 modfile_id, void (*callback)(void* object, ModioResponse response, ModioModfile modfile));
```

C++ wrapper: [[Modfiles#modiogetmodfile]]

API endpoint used: [Get Mod File](https://docs.mod.io/#get-modfile)

Get a file.

## Function parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| object          | `void*` | Context parameter. |
| mod_id          | `u32` | Mod's unique identifier. |
| modfile_id      | `u32` | Modfile's unique identifier. |
| callback        | `void (*callback)(void* object, ModioResponse response, ModioModfile modfile)` | Function called once the process finished. |

## Callback parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| object   | `void*` | Context parameter. |
| response | `ModioResponse` | [[ModioResponse]] object that contains the mod.io response status. |
| modfile  | `ModioModfile` | Resulting [[ModioModfile]] object.  |


## Example:

```c++
void onGetModfile(void* object, ModioResponse response, ModioModfile modfile)
{
  if(response.code == 200)
  {
    //Modfile retrieved successfully
  }
}

[...]

modioGetModfile(NULL, mod_id, modfile_id, &onGetModfile);
```

# modioGetModfiles

```c++
void modioGetModfiles(void* object, u32 mod_id, ModioFilterCreator filter, void (*callback)(void* object, ModioResponse response, ModioModfile modfiles[], u32 modfiles_size));
```

Wrapped by: [[Modfiles#modiogetmodfiles]]

API endpoint used: [Get All Modfiles](https://docs.mod.io/#get-all-modfiles)

Browse modfiles on mod.io, can be filtered using the [[ModioFilterCreator]].

## Function parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| object   | `void*` | Context parameter. |
| mod_id   | `u32` | Mod's unique identifier. |
| filter   | `ModioFilterCreator*` | [[ModioFilterCreator]] object to be customized. |
| callback | `void (*callback)(void* object, ModioResponse response, ModioModfile modfiles[], u32 modfiles_size)` | Function called once the process finished. |

## Callback parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| object        | `void*` | Context parameter. |
| response      | `ModioResponse` | [[ModioResponse]] object that contains the mod.io response status. |
| modfiles      | `ModioModfile*` | [[ModioModfile]] array containing the returned mods. |
| modfiles_size | `u32` | Modfiles array size. |

## Example

```c++

void onGetModfiles(void* object, ModioResponse response, ModioModfile modfiles[], u32 modfiles_size)
{
  if(response.code == 200)
  {
    //Modfiles retrieved successfully
  }
}

[...]

ModioFilterCreator filter;
modioInitFilter(&filter);
modioSetFilterLimit(&filter,3);

modioGetModfiles(NULL, mod_id, filter, &onGetModfiles);
```

# modioAddModfile

```c++
void modioAddModfile(void* object, u32 mod_id, ModioModfileCreator* modfile_creator, void (*callback)
(void* object, ModioResponse response, const ModioModfile& modfile));
```

C++ wrapper: [[Modfiles#modioaddmodfile]]

API endpoint used: [Add Mod File](https://docs.mod.io/#add-mod-file)

Uploads a file to a corresponding mod.

## Function parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| object          | `void*` | Context parameter. |
| mod_id          | `u32` | Mod's unique identifier. |
| modfile_creator | `ModioModfileCreator*` | [[ModioModfileCreator]] object containing the data that will be added. |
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

ModioModfileCreator modfile_creator;
modioInitModfileCreator(&modfile_creator);
modioSetModfilePath(&modfile_creator, "ModExample/modfile/");
modioSetModfileVersion(&modfile_creator, "v1.1.0");
modioSetModfileChangelog(&modfile_creator, "This is a change log, this is a changelog , this is a changelog , this is a changelog , this is a changelog , this is a changelog, this is a changelog , this is a changelog , this is a changelog");

modioAddModfile(NULL, mod.id, modfile_creator, &onModfileAdded);
```

# modioEditModfile

```c++
void modioEditModfile(void* object, u32 mod_id, u32 modfile_id, ModioModfileEditor* modfile_editor, void (*callback)(void* object, ModioResponse response, const ModioModfile& modfile));
```

C++ wrapper: [[Modfiles#modioeditmodfile]]

API endpoint used: [Edit Mod File](https://docs.mod.io/#edit-mod-file)

Updates the details of a corresponding modfile. Only the `changelog` and `active` fields are editable. If you want to update another field, you should [add a new modfile](#modioaddmodfile) instead.

## Function parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| object          | `void*` | Mod's unique identifier. |
| mod_id          | `u32` | Mod's unique identifier. |
| modfile_id      | `u32` | Modfile's unique identifier. |
| modfile_editor | `ModioModfileEditor*` | [[ModioModfileEditor]] object containing the data that will be edited. |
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

ModioModfileEditor modfile_editor;
modioInitModfileEditor(&modfile_editor);
modioSetModfileActive(&modfile_editor,false);
modioSetModfileChangelog(&modfile_editor,(char*)"Stuff was changed on this mod via the examples.");

modioEditModfile(NULL, mod.id, modfile.id, modfile_editor, &onModfileEdited);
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
| modfile_id       | `u32` | [[ModioModfile]] object id. |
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
u32 modioGetModfileState(u32 modfile_id);
```

C++ wrapper: [[Modfiles#modiogetmodfilestate]]

Returns the current state of the downloads. See all the possible [[Modfile states]] returned.

## Function parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| modfile_id | u32 | Modfile unique identifier. |

# modioGetModfileDownloadPercentage

```c++
double modioGetModfileDownloadPercentage(u32 modfile_id);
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

Returns the modfile id given the index. Use with [modioGetInstalledModfilesCount](Modfiles-(C-compatible)#modiogetinstalledmodfilescount) to know how many modfiles are currently installed.