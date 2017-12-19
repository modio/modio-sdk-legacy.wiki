```c++
class Logo
{
public:
  std::string filename;
  std::string original;
  std::string thumb_320x180;
  std::string thumb_640x360;
  std::string thumb_1280x720;
};
```

API schemas: [Logo Object](https://docs.mod.io/#logo-object)

The Logo structure contained inside the [[Game]] and [[Mod]] object.

| Name | Type | Description |
| ---- | ---- | ----------- |
| filename | `std::string` | Image filename, with file extension included |
| original | `std::string` | URL to full-sized image |
| thumb_320x180 | `std::string` | URL to small thumbnail image |
| thumb_640x360 | `std::string` | URL to medium thumbnail image |
| thumb_1280x720 | `std::string` | URL to large thumbnail image |