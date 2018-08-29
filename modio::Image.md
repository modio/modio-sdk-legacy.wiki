The Image class contained by the [[modio::Media]] object.

```c++
class Image
{
public:
  std::string filename;
  std::string original;
  std::string thumb_320x180;
};
```

API schemas: [Image Object](https://docs.mod.io/#image-object)

C compatible base object: [[ModioImage]]

| Name | Type | Description |
| ---- | ---- | ----------- |
| filename | `std::string` | Image filename, with file extension included |
| original | `std::string` | URL to full-sized image |
| thumb_320x180 | `std::string` | URL to the image thumbnail |