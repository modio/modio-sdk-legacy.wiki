API schemas: [Header Object](https://docs.mod.io/#header-object)

C++ wrapper: [[Header]]

```c++
struct ModioImage
{
  char* filename;
  char* original;
  char* thumb_320x180;
  char* thumb_640x360;
  char* thumb_1280x720;
};
```

The ModioHeader structure represents images hosted on mod.io.

| Name | Type | Description |
| ---- | ---- | ----------- |
| filename | `char*` | Image filename, with file extension included |
| original | `char*` | URL to full-sized image |
| thumb_320x180 | `char*` | URL to small thumbnail image |
| thumb_640x360 | `char*` | URL to medium thumbnail image |
| thumb_1280x720 | `char*` | URL to large thumbnail image |