The Logo class contained by the [[modio::Game]] and [[modio::Mod]] object.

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

C compatible base object: [[ModioLogo]]

| Name | Type | Description |
| ---- | ---- | ----------- |
| filename | `std::string` | Logo filename including extension. |
| original | `std::string` | URL to the full-sized logo. |
| thumb_320x180 | `std::string` | URL to the small logo thumbnail. |
| thumb_640x360 | `std::string` | URL to the small logo thumbnail. |
| thumb_1280x720 | `std::string` | URL to the small logo thumbnail. |