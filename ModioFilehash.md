The filehash help us verifying data integrity of [[ModioModfile]] objects.

```c++
struct ModioFilehash
{
  char* md5;
};

```

| Name | Type | Description |
| ---- | ---- | ----------- |
| md5 | `char*` | MD5 filehash of the parent file. |

See also: [API](https://docs.mod.io/#filehash-object), [[modio::Filehash]]