# installModfile

```c++
void Instance::installModfile(modio::Modfile modfile, const std::string& destination_path, const std::function<void(const modio::Response& response)>& callback)
```

Downloads and decompress a mod file into a provided directory.

## Function parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| modfile          | `modio::Modfile modfile` | [[Modfile]] object to be downloaded. |
| destination_path | `const std::string& destination_path` | Directory where the modfile will be installed. |
| callback         | `const std::function<void(const modio::Response& response)>&` | Function called once the process finished. |

## Callback parameteres

| Name | Type | Description |
| ---- | ---- | ----------- |
| response | `const modio::Response&` | [[Response]] object that contains the mod.io response status. |

## Examples

```c++
modio_instance.installModfile(requested_mod.modfile, "mods_dir/modfile", [&](const modio::Response& response)
{
  if(response.code == 200)
  {
    //Modfile successfully installed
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