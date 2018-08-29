The ModioDownload structure contained by the [[ModioModfile]] object.

```c++
struct ModioDownload
{
  char* binary_url;
  u32 date_expires;
};
```
API schemas: [Download Object](https://docs.mod.io/#download-object)

C++ wrapper: [[modio::Download]]

| Name | Type | Description |
| ---- | ---- | ----------- |
| binary_url | `char*` | URL to download the file from the mod.io CDN. |
| date_expires | `u32` | Unix timestamp of when the binary_url will expire. |