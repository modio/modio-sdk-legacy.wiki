# modioGetAllModDependencies

```c++
void modioGetAllModDependencies(void* object, u32 mod_id, void(*callback)(void* object, ModioResponse response, ModioDependency* dependencies_array, u32 dependencies_array_size));
```

Wrapped by: [[Dependencies#getallmoddependencies]]

API endpoint used: [Get All Mod Dependencies](https://docs.mod.io/#get-all-mod-dependenciess)

Get all dependencies the chosen mod has selected. This is useful if a mod requires other mods be installed for it to run.

## Function parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| object   | `void*` | Context parameter. |
| mod_id | `u32` | Mod unique identifier. |
| callback | `void(*callback)(void* object, ModioResponse response, ModioDependency* dependencies_array, u32 dependencies_array_size)` | Function called once the process finished. |

## Callback parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| object                  | `void*` | Context parameter. |
| response                | `ModioResponse` | [[ModioResponse]] object that contains the mod.io response status. |
| dependencies_array      | `ModioDependency*` | [[ModioDependency]] array containing the returned dependencies. |
| dependencies_array_size | `u32` | Dependencies array size. |

## Example

```c++
void onGetAllDependencies(void* object, ModioResponse response, ModioDependency* dependencies_array, u32 dependencies_array_size)
{
  if(response.code == 200)
  {
    //Dependencies retrieved successfully
  }
}

[...]

modioGetAllModDependencies(NULL, mod_id, &onGetAllDependencies);
```