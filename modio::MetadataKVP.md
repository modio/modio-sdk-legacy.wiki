The MetadataKVP structure is handled by the [[Metadata key value pairs]] functions. They represent metadata key value pairs associated with mods.

```c++
class MetadataKVP
{
public:
  std::string metakey;
  std::string metavalue;
};
```

API schemas: [Metadata KVP Object](https://docs.mod.io/#metadata-kvp-object)

C compatible base object: [[ModioMetadataKVP]]

| Name | Type | Description |
| ---- | ---- | ----------- |
| metakey   | `std::string` | The key of the key-value pair. |
| metavalue | `std::string` | The value of the key-value pair. |