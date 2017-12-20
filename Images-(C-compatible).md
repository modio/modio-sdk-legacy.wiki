# modioDownloadImage

```c++
void MODIO_DLL modioDownloadImage(void* object, char* image_url, char* path, void (*callback)(void* object, ModioResponse response, char* path));
```

Wrapped by: [[Media#modiodownloadimage]]

Downloads an image to a desired path given the image url.

## Function parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| object    | `void*` | Context parameter. |
| image_url | `char*` | Image url. |
| path      | `char*` | Path where the image will be downloaded. |
| callback  | `void (*callback)(void* object, ModioResponse response, char* path)` | Function called once the process finished. |

## Callback parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| object    | `void*` | Context parameter. |
| response | `ModioResponse` | [[ModioResponse]] object that contains the mod.io response status. |
| path     | `char*` | Path where the image was downloaded. |

## Example

```c++
void onImageDownloaded(void* object, ModioResponse response)
{
  if(response.code == 200)
  {
    //Image downloaded successfully
  }
}

[...]

modioDownloadImage(NULL, mod.logo.original, (char*)"mods_dir/full.png", &onImageDownloaded);
```

# modioEditModLogo

```c++
void MODIO_DLL modioEditModLogo(void* object, int mod_id, char* path, void (*callback)(void* object, ModioResponse response, int mod_id));
```

Wrapped by: [[Media#modioeditmodlogo]]

API endpoint used: [Add Mod Media](https://docs.mod.io/#add-mod-media)

Uploads a new logo image to a corresponding mod.

## Function parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| object   | `void*` | Context parameter. |
| mod_id   | `int` | Mod's unique identifier. |
| path     | `char*` | Image's local path to be uploaded. |
| callback | `void (*callback)(void* object, ModioResponse response, int mod_id)` | Function called once the process finished. |

## Callback parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| object   | `void*` | Context parameter. |
| response | `ModioResponse` | [[ModioResponse]] object that contains the mod.io response status. |
| mod_id   | `int` | Mod's unique identifier. |

## Example

```c++
void onModLogoEdited(void* object, ModioResponse response, int mod_id)
{
  if(response.code == 201)
  {
    //Logo edited successfully
  }
}

[...]

modioEditModLogo(NULL, mod.id, (char*)"ModExample/logo.png", &onModLogoEdited);
```