```c++
struct ModioHeader
{
  char* filename;
  char* original;
};
```

API schemas: [Header Object](https://docs.mod.io/#header-object)

C++ wrapper: [[modio::Header]]

The ModioHeader structure contained by the [[ModioGame]] object.

| Name | Type | Description |
| ---- | ---- | ----------- |
| filename | `char*` | Header image filename including extension. |
| original | `char*` | URL to the full-sized header image. |