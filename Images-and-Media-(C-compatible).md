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

# modioAddModLogo

```c++
void modioAddModLogo(void* object, u32 mod_id, char* logo_path, void (*callback)(void* object, ModioResponse response));
```

Wrapped by: [[Media and Images#modioaddmodlogo]]

API endpoint used: [Add Mod Media](https://docs.mod.io/#add-mod-media)

Adds a new logo image to a corresponding mod.

## Function parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| object    | `void*` | Context parameter. |
| mod_id    | `u32` | Mod's unique identifier. |
| logo_path | `char*` | Image's local path to be uploaded. |
| callback  | `void (*callback)(void* object, ModioResponse response)` | Function called once the process finished. |

## Callback parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| object   | `void*` | Context parameter. |
| response | `ModioResponse` | [[ModioResponse]] object that contains the mod.io response status. |

## Example

```c++
void onModLogoEdited(void* object, ModioResponse response)
{
  if(response.code == 201)
  {
    //Logo edited successfully
  }
}

[...]

modioAddModLogo(NULL, mod_id, (char*)"ModExample/logo.png", &onModLogoEdited);
```

# modioAddModImages

```c++
void modioAddModImages(void* object, u32 mod_id, char** image_paths_array, u32 image_paths_array_size, void (*callback)(void* object, ModioResponse response));
```

Wrapped by: [[Media and Images#modioaddmodimages]]

API endpoint used: [Add Mod Media](https://docs.mod.io/#add-mod-media)

Adds a new logo image to a corresponding mod.

## Function parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| object                 | `void*` | Context parameter. |
| mod_id                 | `u32` | Mod's unique identifier. |
| image_paths_array      | `char**` | Array containing the images paths to be added. |
| image_paths_array_size | `u32` | Images array size. |
| callback               | `void (*callback)(void* object, ModioResponse response)` | Function called once the process finished. |

## Callback parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| object   | `void*` | Context parameter. |
| response | `ModioResponse` | [[ModioResponse]] object that contains the mod.io response status. |

## Example

```c++
void modioAddModImages(void* object, ModioResponse response)
{
  if(response.code == 201)
  {
    //Logo edited successfully
  }
}

[...]

char **images_array = (char **)malloc(1);
images_array[0] = (char *)malloc(100);
strcpy(images_array[0], "../ModExample/logo.png\0");

modioAddModImages(NULL, mod_id, images_array, 1, &onModLogoEdited);
```