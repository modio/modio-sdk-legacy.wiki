# modioDownloadImage

```c++
void modioDownloadImage(char* image_url, char* path, void (*callback)(ModioResponse* response, char* path))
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
void onImageDownloaded(ModioResponse* response, char* path)
{
  if(response->code == 200)
  {
    //Image downloaded successfully
  }
}

[...]

modioDownloadImage(mod->logo->thumb_640x360, (char*)"mods_dir/full.png", &onImageDownloaded);
```

# modioEditModLogo

```c++
void modioEditModLogo(int mod_id, char* path, void (*callback)(ModioResponse* response, int mod_id));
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
void onModLogoEdited(ModioResponse* response, int mod_id)
{
  if(response->code == 200)
  {
    //Mod logo edited successfully
  }
}

[...]

modioEditModLogo(mod_id, (char*)"ModExample/logo.png", &onModLogoEdited)
```