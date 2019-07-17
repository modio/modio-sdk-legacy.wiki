Mod images, videos and 3d models.

```c++
struct ModioMedia
{
  char** youtube_array;
  u32 youtube_size;
  char** sketchfab_array;
  u32 sketchfab_size;
  ModioImage* images_array;
  u32 images_size;
};
```

| Name | Type | Description |
| ---- | ---- | ----------- |
| youtube_array   | `char**` | Youtube links array |
| youtube_size    | `u32` | Yourube links array size |
| sketchfab_array | `char**` | Sketchfab links array |
| sketchfab_size  | `u32` | Sketchfab links array size |
| images_array    | `ModioImage*` | [[ModioImage]] object array |
| images_size     | `u32` | Images array size |

See also: [Mod Object](https://docs.mod.io/#mod-object), [[modio::Media]]