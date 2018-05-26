# getMetadataKVP

```c++
void Instance::getMetadataKVP(u32 mod_id, const std::function<void(const modio::Response& response, std::vector<modio::MetadataKVP> metadata_kvp)>& callback);
```

API endpoint used: [Get All Mod KVP Metadata](https://docs.mod.io/#get-all-mod-kvp-metadata)

Returns a vector containing all corresponding mod's [[MetadadataKVP]] objects.

## Function parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| mod_id   | `u32` | Id of the corresponding mod. |
| callback | `std::function<void(const modio::Response& response, std::vector<modio::MetadataKVP> metadata_kvp)>&` | Function called once the process finished. |

## Callback parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| response     | `const modio::Response&` | [[Response]] object that contains the mod.io response status. |
| metadata_kvp | `std::vector<modio::MetadataKVP>` | Vector containing the returned [[MetadataKVP]] objects. |

## Example

```c++
modio_instance.getMetadataKVP(mod_id, [&](const modio::Response &response, std::vector<modio::MetadataKVP> metadata_kvp) {
  if(response.code == 200)
  {
    //Metadata KVP successfully retrieved
  }
});
```