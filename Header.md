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

The Header structure contained by the [[Game]] object.

| Name | Type | Description |
| ---- | ---- | ----------- |
| filename | `std::string` | Header image filename including extension. |
| original | `std::string` | URL to full-sized header. |