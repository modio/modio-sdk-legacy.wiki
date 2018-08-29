The Download class contained by the [[modio::Modfile]] object.

```c++
class Download
{
public:
  u32 date_expires;
  std::string binary_url;
};
```

API schemas: [Download Object](https://docs.mod.io/#download-object)

C compatible base object: [[ModioDownload]]

| Name | Type | Description |
| ---- | ---- | ----------- |
| date_expires | `u32` | Unix timestamp of when the binary_url will expire. |
| binary_url   | `std::string` | URL to download the file from the mod.io CDN. |