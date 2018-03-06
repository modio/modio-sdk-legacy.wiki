# getAllModComments

```c++
void Instance::getAllModComments(u32 mod_id, modio::FilterCreator &filter, const std::function<void(const modio::Response &response, const std::vector<modio::Comment>& comments)>& callback);
```

API endpoint used: [Get All Mods](https://docs.mod.io/#get-all-mod-comments)

Get all comments posted in the mods profile, can be filtered using the [[FilterCreator]].

## Function parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| mid_id         | `u32` | Unique id of the mod. |
| filter_creator | `modio::FilterCreator&` | [[FilterCreator]] object to be customized. |
| callback       | `const modio::Response &response, const std::vector<modio::Comment>& comments)>&` | Function called once the process finished. |

## Callback parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| response | `const modio::Response&` | [[Response]] object that contains the mod.io response status. |
| comments | `const std::vector<modio::Comment>&` | Vector containing the returned mods. |

## Example

```c++
modio::FilterCreator filter_creator;
filter_creator.setFilterLimit(3);

modio_instance.getAllModComments(mod_id, filter, [&](const modio::Response& response, const std::vector<modio::Comment> & comments)
{
  if(response.code == 200)
  {
    //Mod comments successfully retrieved
  }
});
```