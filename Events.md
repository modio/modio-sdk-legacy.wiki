# getAllModEvents

```c++
void getAllModEvents(modio::FilterCreator& filter, const std::function<void(const modio::Response&, const std::vector<modio::ModEvent> & mod_events)>& callback);

```

API endpoint used: [Get All Mod Events](https://docs.mod.io/#get-all-mod-events)

Get all mods events for the corresponding game sorted by latest event first. The result can be filtered using the [[modio::FilterCreator]].

## Function parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| filter_creator | `modio::FilterCreator&` | [[modio::FilterCreator]] object to be customized. |
| callback       | `const std::function<void(const modio::Response&, const std::vector<modio::ModEvent> & mod_events)>&` | Function called once the process finished. |

## Callback parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| response   | `const modio::Response&` | [[modio::Response]] object that contains the mod.io response status. |
| mod_events | `std::vector<modio::ModEvent>` | Vector containing the [[modio::ModEvent]] objects returned. |

## Example

```c++
modio_instance.getAllModEvents(filter, [&](const modio::Response& response, const std::vector<modio::ModEvent> & mod_events)
{
  if(response.code == 200)
  {
    //Mod events successfully retrieved
  }
});
```

# getModEvents

```c++
void getModEvents(u32 mod_id, modio::FilterCreator& filter, const std::function<void(const modio::Response&, const std::vector<modio::ModEvent> & mod_events)>& callback);
```

API endpoint used: [Get Mod Events](https://docs.mod.io/#get-mod-events)

Get the event log for a mod, showing changes made sorted by latest event first. The result can be filtered using the [[modio::FilterCreator]].

## Function parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| mod_id         | `u32` | Mod's unique identifier. |
| filter_creator | `modio::FilterCreator&` | [[modio::FilterCreator]] object to be customized. |
| callback       | `const std::function<void(const modio::Response&, const std::vector<modio::ModEvent> & mod_events)>&` | Function called once the process finished. |

## Callback parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| response   | `const modio::Response&` | [[modio::Response]] object that contains the mod.io response status. |
| mod_events | `std::vector<modio::ModEvent>` | Vector containing the [[modio::ModEvent]] objects returned. |

## Example

```c++
modio_instance.getModEvents(mod_id, filter, [&](const modio::Response& response, const std::vector<modio::ModEvent> & mod_events)
{
  if(response.code == 200)
  {
    //Mod events successfully retrieved
  }
});
```