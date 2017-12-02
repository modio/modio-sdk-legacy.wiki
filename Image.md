```c++
class Image
{
public:
  std::string filename;
  std::string original;
  std::string thumb_320x180;
  std::string thumb_640x360;
  std::string thumb_1280x720;
};
```

API schemas: [Logo Object](https://docs.mod.io/#logo-object), [Icon Object](https://docs.mod.io/#icon-object), [Header Object](https://docs.mod.io/#header-object), [Avatar Object](https://docs.mod.io/#avatar-object)

The ModioImage structure represents images hosted on mod.io.

| Name | Type | Description |
| ---- | ---- | ----------- |
| filename | `std::string` | Image filename, with file extension included |
| original | `std::string` | URL to full-sized image |
| thumb_320x180 | `std::string` | URL to small thumbnail image |
| thumb_640x360 | `std::string` | URL to medium thumbnail image |
| thumb_1280x720 | `std::string` | URL to large thumbnail image |