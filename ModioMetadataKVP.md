Mod metadata key value pair.

```c++
struct ModioMetadataKVP
{
  char* metakey;
  char* metavalue;
};
```

| Name | Type | Description |
| ---- | ---- | ----------- |
| metakey   | `char*` | The key of the key-value pair. |
| metavalue | `char*` | The value of the key-value pair. |

See also: [API](https://docs.mod.io/#metadata-kvp-object), [[modio::MetadataKVP]]