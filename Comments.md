# getAllModComments

```c++
void Instance::getAllModComments(u32 mod_id, modio::FilterCreator &filter, const std::function<void(const modio::Response &response, const std::vector<modio::Comment>& comments)>& callback);
```

API endpoint used: [Get All Mod Comments](https://docs.mod.io/#get-all-mod-comments)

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

# deleteModComment

```c++
void Instance::deleteModComment(u32 mod_id, u32 comment_id, const std::function<void(const modio::Response &response)>& callback);
```

API endpoint used: [Delete Mod Comment](https://docs.mod.io/#delete-mod-comment)

Delete a comment from a mod profile, can be filtered using the [[FilterCreator]].

## Function parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| mid_id     | `u32` | Unique id of the mod. |
| comment_id | `u32` | Unique id of the comment. |
| callback   | `const std::function<void(const modio::Response &response)>&` | Function called once the process finished. |

## Callback parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| response | `const modio::Response&` | [[Response]] object that contains the mod.io response status. |

## Example

```c++
modio_instance.deleteModComment(mod_id, comment_id, [&](const modio::Response& response)
{
  if(response.code == 204)
  {
    //Mod comment successfully deleted
  }
});
```