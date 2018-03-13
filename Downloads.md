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

# setDownloadListener

```c++
void setDownloadListener(const std::function<void(u32 response_code, u32 mod_id)> &callback);
```

Registers a function to be called every time a mod is installed.

| Name | Type | Description |
| ---- | ---- | ----------- |
| callback | const std::function<void(u32 response_code, u32 mod_id)>& | Function to be called every time a mod is installed. |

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
std::list<QueuedModDownload*> getModDownloadQueue();
```

Returns a `std::list` of [[QueuedModDownload]] objects which represents the mods that are currently queued to be installed.

# getInstalledMods

```c++
std::vector<modio::InstalledMod> getInstalledMods();
```

Returns a `std::vector` of [[InstalledMod]] objects which represents the mods that are locally installed.