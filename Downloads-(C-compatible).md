# modioInstallMod

```c++
void modioInstallMod(u32 mod_id);
```

C++ wrapper: [[Downloads#installmod]]

Adds the corresponding mod to download queue to be installed locally.

## Function parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| mod_id | `u32` | Mod's unique identifier. |

## Examples

```c++
modioInstallMod(mod_id);
```

# modioUninstallMod

```c++
void modioUninstallMod(u32 mod_id);
```

C++ wrapper: [[Downloads#uninstallmod]]

Removes the corresponding mod from the local storage.

## Function parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| mod_id | `u32` | Mod's unique identifier. |

## Examples

```c++
modioUninstallMod(mod_id);
```

# modioPauseDownloads

```c++
void modioPauseDownloads();
```

C++ wrapper: [[Downloads#pausedownloads]]

Pauses the current downloads. The state of the download queue is stored to it can be continued even after the mod.io SDK is shutdown.

## Examples

```c++
modioPauseDownloads();
```

# modioResumeDownloads

```c++
void modioResumeDownloads();
```

C++ wrapper: [[Downloads#resumedownloads]]

Resumes the downloads after a pause.

## Examples

```c++
modioResumeDownloads();
```

# modioPrioritizeModDownload

```c++
void modioPrioritizeModDownload(u32 mod_id);
```

C++ wrapper: [[Downloads#prioritizemoddownload]]

Puts the corresponding mod download to the front of the download queue.

## Function parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| mod_id | `u32` | Mod's unique identifier. |

## Examples

```c++
modioPrioritizeModDownload(mod_id);
```

# modioSetDownloadListener

```c++
void modioSetDownloadListener(void (*callback)(u32 response_code, u32 mod_id));
```

C++ wrapper: [[Downloads#setdownloadlistener]]

Registers a function to be called every time a mod is installed.

## Function parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| callback | `void (*callback)(u32 response_code, u32 mod_id)` | Function to be called every time a mod is installed. |

## Callback parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| response_code | `u32` | Response code from mod.io backend. See [[Response Codes]]. |
| mod_id        | `u32` | Id of the mod that was just installed. |

## Examples

```c++
void onModInstalled(u32 response_code, u32 mod_id)
{
  if (response_code == 200)
  {
    //Mod installed successfully
  }
}

[...]

modioSetDownloadListener(&onModInstalled);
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