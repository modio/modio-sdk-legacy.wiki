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