```c++
struct ModioMedia
{
  char** youtube_array;
  int youtube_size;
  char** sketchfab_array;
  int sketchfab_size;
  ModioImage* images_array;
  int images_size;
};
```

API schema: [Mod Object](https://docs.mod.io/#mod-object)

| Name | Type | Description |
| ---- | ---- | ----------- |
| youtube_array | `char**` | Youtube links array |
| youtube_size | `int` | Yourube links array size |
| sketchfab_array | `char**` | Sketchfab links array |
| sketchfab_size | `sketchfab_size` | Sketchfab links array size |
| images_array | `ModioImage*` | [[ModioImage]] object array containing the  |
| images_size | `int` | Images array size |