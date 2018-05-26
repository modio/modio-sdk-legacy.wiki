# modioGetMetadataKVP

```c++
void modioGetMetadataKVP(void* object, u32 mod_id, void (*callback)(void* object, ModioResponse response, ModioMetadataKVP* metadata_kvp_array, u32 metadata_kvp_array_size));
```

Wrapped by: [[Tags#modiogettags]]

API endpoint used: [Get All Mod KVP Metadata](https://docs.mod.io/#get-all-mod-kvp-metadata)

Returns an array containing all corresponding mod's [[ModioMetadataKVP]] objects.

## Function parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| object   | `void*` | Context paramter. |
| mod_id   | `u32` | Mod's unique identifier. |
| callback | `void (*callback)(void* object, ModioResponse response, ModioMetadataKVP* metadata_kvp_array, u32 metadata_kvp_array_size)` | Function called once the process finished. |

## Callback parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| object                  | `void*` | Context paramter. |
| response                | `ModioResponse` | [[ModioResponse]] object that contains the mod.io response status. |
| metadata_kvp_array      | `ModioMetadataKVP*` | Array containing the [[ModioMetadataKVP]] objects returned. |
| metadata_kvp_array_size | `u32` | Tags array size. |

## Example

```c++
void onGetMetadataKVP(void *object, ModioResponse response, ModioMetadataKVP *metadata_kvp_array, u32 metadata_kvp_array_size)
{
  if(response.code == 200)
  {
    //Metadata KVP retrieved successfully
  }
}

[...]

modioGetMetadataKVP(NULL, mod_id, &onGetMetadataKVP);
```