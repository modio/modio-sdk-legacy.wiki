The ModioMetadataKVP structure is handled by the [[Metadata key value pairs (C compatible)]] functions. They represent metadata key value pairs associated with mods.

```c++
struct ModioMetadataKVP
{
  char* metakey;
  char* metavalue;
};
```

API schemas: [Metadata KVP Object](https://docs.mod.io/#metadata-kvp-object)

C++ wrapper: [[modio::MetadataKVP]]

| Name | Type | Description |
| ---- | ---- | ----------- |
| metakey   | `char*` | The key of the key-value pair. |
| metavalue | `char*` | The value of the key-value pair. |