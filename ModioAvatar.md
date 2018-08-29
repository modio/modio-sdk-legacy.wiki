The ModioAvatar structure contained by the [[ModioUser]] object.

```c++
struct ModioAvatar
{
  char* filename;
  char* original;
  char* thumb_50x50;
  char* thumb_100x100;
};
```
API schemas: [Avatar Object](https://docs.mod.io/#avatar-object)

C++ wrapper: [[modio::Avatar]]

| Name | Type | Description |
| ---- | ---- | ----------- |
| filename | `char*` | Avatar filename including extension. |
| original | `char*` | URL to the full-sized avatar. |
| thumb_50x50 | `char*` | URL to the small thumbnail image. |
| thumb_100x100 | `char*` | URL to the medium thumbnail image. |