Header image of a [[ModioGame]] object.

```c++
struct ModioHeader
{
  char* filename;
  char* original;
};
```

| Name | Type | Description |
| ---- | ---- | ----------- |
| filename | `char*` | Header image filename including extension. |
| original | `char*` | URL to the full-sized header image. |

See also: [API](https://docs.mod.io/#header-object), [[modio::Header]]