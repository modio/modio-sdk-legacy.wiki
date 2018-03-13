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

# getModfileState

```c++
u32 Instance::getModfileState(u32 modfile_id)
```

Returns the current state of the downloads. See all the possible [[Modfile states]] returned.

## Function parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| modfile_id | u32 | Modfile unique identifier. |

# getModfileDownloadPercentage

```c++
double Instance::getModfileDownloadPercentage(u32 modfile_id)
```

Returns the current percentage of the modfile downloaded. Returns -1 if the modfile is not being currently downloaded.

## Function parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| modfile_id | u32 | Modfile unique identifier. |

# uninstallModfile

```c++
bool uninstallModfile(u32 modfile_id)
```

Removes the locally installed modfile folder.

## Function parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| modfile_id | u32 | Modfile unique identifier. |

# getInstalledModfileIds

```c++
std::vector<u32> getInstalledModfileIds()
```

Returns a std::vector containing the ids of the modfiles installed locally.