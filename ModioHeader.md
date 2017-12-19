API schemas: [Header Object](https://docs.mod.io/#header-object)

C++ wrapper: [[Header]]

```c++
struct ModioHeader
{
  char* filename;
  char* original;
};
```

The ModioHeader structure represents images hosted on mod.io.

| Name | Type | Description |
| ---- | ---- | ----------- |
| filename | `char*` | Header image filename including extension. |
| original | `char*` | URL to the full-sized header image. |