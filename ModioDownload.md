Download url contained by the [[ModioModfile]] object.

```c++
struct ModioDownload
{
  char* binary_url;
  u32 date_expires;
};
```

| Name | Type | Description |
| ---- | ---- | ----------- |
| binary_url | `char*` | URL to download the file from the mod.io CDN. |
| date_expires | `u32` | Unix timestamp of when the binary_url will expire. |

See also: [API](https://docs.mod.io/#download-object), [[modio::Download]]