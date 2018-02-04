# modioGetModEvents

```c++
void modioGetModEvents(void* object, u32 mod_id, ModioFilterCreator filter, void (*callback)(void* object, ModioResponse response, ModioModEvent* mod_events_array, u32 mod_events_array_size));
```

Wrapped by: [[Events#modiogetmodevents]]

API endpoint used: [Get All Mod Events](https://docs.mod.io/#get-mod-events)

Returns all the tags corresponding a mod.

## Function parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| object   | `void*` | Context paramter. |
| mod_id   | `u32` | Mod's unique identifier. |
| filter   | `ModioFilterCreator*` | [[ModioFilterCreator]] object to be customized. |
| callback | `void (*callback)(void* object, ModioResponse response, ModioModEvent* mod_events_array, u32 mod_events_array_size)` | Function called once the process finished. |

## Callback parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| object                | `void*` | Context paramter. |
| response              | `ModioResponse` | [[ModioResponse]] object that contains the mod.io response status. |
| mod_events_array      | `ModioModEvent*` | Array containing the [[ModioModEvents]] objects returned. |
| mod_events_array_size | `u32` | Mod events array size. |

## Example

```c++
void onGetModEvents(void* object, ModioResponse response, ModioModEvent* mod_events_array, u32 mod_events_array_size)
{
  if(response.code == 200)
  {
    //Tags retrieved successfully
  }
}

[...]

ModioFilterCreator filter_creator;
modioInitFilter(&filter_creator);
modioSetFilterLimit(&filter_creator,3);

modioGetModEvents(NULL, mod_id, filter, &onGetModEvents);
```

# modioGetAllModEvents

```c++
void modioGetAllModEvents(void* object, ModioFilterCreator filter, void (*callback)(void* object, ModioResponse response, ModioModEvent* mod_events_array, u32 mod_events_array_size));
```

Wrapped by: [[Events#modiogetallmodevents]]

API endpoint used: [Get All Mod Events](https://docs.mod.io/#get-all-mod-events)

Returns all the tags corresponding a mod.

## Function parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| object   | `void*` | Context paramter. |
| filter   | `ModioFilterCreator*` | [[ModioFilterCreator]] object to be customized. |
| callback | `void (*callback)(void* object, ModioResponse response, ModioModEvent* mod_events_array, u32 mod_events_array_size)` | Function called once the process finished. |

## Callback parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| object                | `void*` | Context paramter. |
| response              | `ModioResponse` | [[ModioResponse]] object that contains the mod.io response status. |
| mod_events_array      | `ModioModEvent*` | Array containing the [[ModioModEvents]] objects returned. |
| mod_events_array_size | `u32` | Mod events array size. |

## Example

```c++
void onGetAllModEvents(void* object, ModioResponse response, ModioModEvent* mod_events_array, u32 mod_events_array_size)
{
  if(response.code == 200)
  {
    //Tags retrieved successfully
  }
}

[...]

ModioFilterCreator filter_creator;
modioInitFilter(&filter_creator);
modioSetFilterLimit(&filter_creator,3);

modioGetModEvents(NULL, filter, &onGetAllModEvents);
```