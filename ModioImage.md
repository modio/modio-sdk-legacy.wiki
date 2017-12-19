```c++
struct ModioImage
{
  char* filename;
  char* original;
  char* thumb_320x180;
};
```

API schema: [Image Object](https://docs.mod.io/#image-object)

C++ wrapper: [[Image]]

The ModioImage class contained by the [[ModioMedia]] object.

| Name | Type | Description |
| ---- | ---- | ----------- |
| filename | `char*` | Image filename including extension. |
| original | `char*` | URL to the full-sized image. |
| thumb_320x180 | `char*` | URL to the image thumbnail. |