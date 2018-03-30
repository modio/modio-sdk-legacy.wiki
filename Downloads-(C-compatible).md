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

# modioGetModDownloadQueueSize

```c++
u32 modioGetModDownloadQueueSize();
```

C++ wrapper: [[Downloads#getmoddownloadqueuesize]]

Returns the size of the download queue.

## Examples

```c++
u32 queue_size = modioGetModDownloadQueueSize();
```

# modioGetModDownloadQueue

```c++
void modioGetModDownloadQueue(ModioQueuedModDownload* download_queue);
```

C++ wrapper: [[Downloads#getmoddownloadqueue]]

Registers a function to be called every time a mod is installed.

Returns an array of [[ModioQueuedModDownload]] objects which represents the mods that are currently queued to be installed.

## Function parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| download_queue | `ModioQueuedModDownload*` | Array where the contents of the queue will be copied. |

## Examples

```c++
u32 queue_size = modioGetModDownloadQueueSize();
ModioQueuedModDownload *download_queue = malloc(queue_size * sizeof(*download_queue));
modioGetModDownloadQueue(download_queue);

[...]

free(download_queue);
```

# modioGetInstalledModsSize

```c++
u32 modioGetInstalledModsSize();
```

C++ wrapper: [[Downloads#getinstalledmodssize]]

Returns the amounts of mods installed locally.

## Examples

```c++
u32 installed_mods_size = modioGetInstalledModsSize();
```

# modioGetInstalledMods

```c++
void modioGetInstalledMods(ModioInstalledMod* installed_mods);
```

C++ wrapper: [[Downloads#getinstalledmods]]

Returns an array of [[ModioInstalledMod]] objects which represents the mods that are locally installed.

## Function parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| installed_mods | `ModioInstalledMod*` | Array where the contents of the installed mods data will be copied. |

## Examples

```c++
u32 installed_mods_size = modioGetInstalledModsSize();
ModioInstalledMod* installed_mods = malloc(installed_mods_size * sizeof(*installed_mods));
modioGetInstalledMods(installed_mods);

[...]

free(installed_mods);
```

# modioGetModState

```c++
u32 modioGetModState(u32 mod_id);
```

C++ wrapper: [[Downloads#getmodstate]]

Returns the state of the corresponding mod, see [[Mod states]].

## Function parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| mod_id | `u32` | Mod's unique identifier. |

## Examples

```c++
u32 mod_state = modioGetModState(mod_id);
```