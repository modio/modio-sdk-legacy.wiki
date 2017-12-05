# downloadImage

```c++
void Instance::downloadImage(const std::string& image_url, const std::string& path, const std::function<void(const modio::Response&, const std::string& path)>& callback);
```

Downloads an image to a desired path given the image url.

## Function parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| image_url | `char*` | Image url. |
| path      | `char*` | Path where the image will be downloaded. |
| callback  | `void (*callback)(ModioResponse* response, char* path)` | Function called once the process finished. |

## Callback parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| response | `ModioResponse*` | [[ModioResponse]] object that contains the mod.io response status. |
| path     | `char*` | Path where the image was downloaded. |

## Example

```c++
modio_instance.downloadImage(mod.logo.original, "mods_dir/original.png", [&](const modio::Response& response, const std::string& path)
{
  if(response.code == 200)
  {
    //Image downloaded successfully
  }
});

```

# editModLogo

```c++
void Instance::editModLogo(u32 mod_id, const std::string& path, const std::function<void(const modio::Response&, u32 mod_id)>& callback);
```

API endpoint used: [Add Mod Media](https://docs.mod.io/#add-mod-media)

Uploads a new logo image to a corresponding mod.

## Function parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| mod_id   | `int` | Mod's unique identifier. |
| path     | `char*` | Image's local path to be uploaded. |
| callback | `void (*callback)(ModioResponse* response, int mod_id)` | Function called once the process finished. |

## Callback parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| response | `ModioResponse*` | [[ModioResponse]] object that contains the mod.io response status. |
| mod_id   | `int` | Mod's unique identifier. |

## Example

```c++
modio_instance.editModLogo(mod.id, "ModExample/logo.png", [&](const modio::Response& response, u32 mod_id)
{
  if(response.code == 200)
  {
    //Mod logo edited successfully
  }
});
```