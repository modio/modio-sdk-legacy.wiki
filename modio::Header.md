The Header class contained by the [[modio::Game]] object.

```c++
class Header
{
public:
  std::string filename;
  std::string original;
};
```

API schemas: [Header Object](https://docs.mod.io/#header-object)

C compatible base object: [[ModioHeader]]

| Name | Type | Description |
| ---- | ---- | ----------- |
| filename | `std::string` | Header image filename including extension. |
| original | `std::string` | URL to full-sized header. |