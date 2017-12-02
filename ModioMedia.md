```c++
class Media
{
public:
  std::vector<std::string> youtube;
  std::vector<std::string> sketchfab;
  std::vector<Image> images;
};
```

API schema: [Mod Object](https://docs.mod.io/#mod-object)

| Name | Type | Description |
| ---- | ---- | ----------- |
| youtube | `std::vector<std::string>` | Youtube links vector |
| sketchfab | `std::vector<std::string>` | Sketchfab links vector |
| images | `std::vector<Image>` | [[Image]] object vector |