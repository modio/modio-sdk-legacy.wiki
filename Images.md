# downloadImage

```c++
void Instance::downloadImage(const std::string& image_url, const std::string& path, const std::function<void(const modio::Response&)>& callback);
```

Downloads an image to a desired path given the image url.

## Function parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| image_url | `const std::string&` | Image url. |
| path      | `const std::string&` | Path where the image will be downloaded. |
| callback  | `const std::function<void(const modio::Response&)>&` | Function called once the process finished. |

## Callback parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| response | `const modio::Response&` | [[Response]] object that contains the mod.io response status. |

## Example

```c++
modio_instance.downloadImage(mod.logo.original, "mods_dir/original.png", [&](const modio::Response& response)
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
| mod_id   | `u32` | Mod's unique identifier. |
| path     | `const std::string&` | Image's local path to be uploaded. |
| callback | `const std::function<void(const modio::Response&, u32 mod_id)>&` | Function called once the process finished. |

## Callback parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| response | `const modio::Response&` | [[Response]] object that contains the mod.io response status. |
| mod_id   | `u32` | Mod's unique identifier. |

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