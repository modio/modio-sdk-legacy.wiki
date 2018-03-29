# installMod

```c++
void Instance::installMod(modio::Mod mod_id)
```

Adds the corresponding mod to download queue to be installed locally.

## Function parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| mod_id | `u32` | Mod's unique identifier. |

## Examples

```c++
modio_instance.installMod(mod_id);
```

# uninstallMod

```c++
void Instance::uninstallModfile(u32 mod_id)
```

Removes the corresponding mod from the local storage.

## Function parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| mod_id | `u32` | Mod's unique identifier. |

## Examples

```c++
modio_instance.uninstallMod(mod_id);
```

# pauseDownloads

```c++
void Instance::pauseDownloads()
```

Pauses the current downloads. The state of the download queue is stored to it can be continued even after the mod.io SDK is shutdown.

## Examples

```c++
modio_instance.pauseDownloads();
```

# resumeDownloads

```c++
void Instance::resumeDownloads()
```

Resumes the downloads after a pause.

## Examples

```c++
modio_instance.resumeDownloads();
```

# prioritizeModDownload

```c++
void Instance::prioritizeModDownload(u32 mod_id)
```

Puts the corresponding mod download to the front of the download queue.

## Function parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| mod_id | `u32` | Mod's unique identifier. |

## Examples

```c++
modio_instance.prioritizeModDownload(mod_id);
```

# setDownloadListener

```c++
void Instance::setDownloadListener(const std::function<void(u32 response_code, u32 mod_id)> &callback);
```

Registers a function to be called every time a mod is installed.

## Function parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| callback | const std::function<void(u32 response_code, u32 mod_id)>& | Function to be called every time a mod is installed. |

## Callback parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| response | `const modio::Response&` | [[Response]] object that contains the mod.io response status. |
| mod_id     | `u32` | Id of the mod that was just installed. |

## Examples

```c++
modio_instance.setDownloadListener([&](u32 response_code, u32 mod_id) {
  if (response_code == 200)
  {
    //Mod successfully installed
  }
});
```

# getModDownloadQueue

```c++
std::list<QueuedModDownload*> Instance::getModDownloadQueue();
```

Returns a `std::list` of [[QueuedModDownload]] objects which represents the mods that are currently queued to be installed.

## Examples

```c++
modio_instance.setDownloadListener([&](u32 response_code, u32 mod_id) {
  if (response_code == 200)
  {
    //Mod successfully installed
  }
});
```

# getInstalledMods

```c++
std::vector<modio::InstalledMod> Instance::getInstalledMods();
```

Returns a `std::vector` of [[InstalledMod]] objects which represents the mods that are locally installed.

## Examples

```c++
std::vector installed_mods = modio_instance.getInstalledMods();
```

# getModState

```c++
u32 Instance::getModState(u32 mod_id);
```

Returns the state of the corresponding mod, see [[Mod states]].

## Examples

```c++
u32 mod_state = modio_instance.getModState(mod_id);
```