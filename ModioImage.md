API schema: [Image Object](https://docs.mod.io/#image-object)

C++ wrapper: [[Image]]

```c++
struct ModioImage
{
  char* filename;
  char* original;
  char* thumb_320x180;
};
```

The ModioImage structure represents images hosted on mod.io.

| Name | Type | Description |
| ---- | ---- | ----------- |
| filename | `char*` | Image filename including extension. |
| original | `char*` | URL to the full-sized image. |
| thumb_320x180 | `char*` | URL to the image thumbnail. |