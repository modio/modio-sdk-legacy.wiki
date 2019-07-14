The filehash help us verifying data integrity of [[modio::Modfile]] objects.

```c++
class Filehash
{
public:
  std::string md5;
};
```

| Name | Type | Description |
| ---- | ---- | ----------- |
| md5 | `std::string` | MD5 filehash of the parent file. |

See also: [API](https://docs.mod.io/#filehash-object), [[ModioFilehash]]