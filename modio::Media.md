Mod images, videos and 3d models.

```c++
class Media
{
public:
  std::vector<std::string> youtube;
  std::vector<std::string> sketchfab;
  std::vector<Image> images;
};
```

| Name | Type | Description |
| ---- | ---- | ----------- |
| youtube | `std::vector<std::string>` | Youtube links vector |
| sketchfab | `std::vector<std::string>` | Sketchfab links vector |
| images | `std::vector<Image>` | [[modio::Image]] object vector |

See also: [Media Object](https://docs.mod.io/#media-object), [[ModioMedia]]