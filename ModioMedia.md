API schema: [Mod Object](https://docs.mod.io/#mod-object)

C++ wrapper: [[Media]]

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

| Name | Type | Description |
| ---- | ---- | ----------- |
| youtube_array	| `char**`	| Youtube links array |
| youtube_size	| `u32`		| Yourube links array size |
| sketchfab_array| `char**`	| Sketchfab links array |
| sketchfab_size	| `u32`		| Sketchfab links array size |
| images_array	| `ModioImage*`	| [[ModioImage]] object array |
| images_size	| `u32`		| Images array size |