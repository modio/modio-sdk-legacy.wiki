# getTags

```c++
void Instance::getTags(u32 mod_id, const std::function<void(const modio::Response& response, std::vector<modio::Tag> tags)>& callback)
```

API endpoint used: [Get All Mod Tags](https://docs.mod.io/#get-all-mod-tags)

Returns all the tags corresponding a mod.

## Function parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| mod_id   | `u32` | Mod's unique identifier. |
| callback | `const std::function<void(const modio::Response& response, std::vector<modio::Tag> tags)>&` | Function called once the process finished. |

## Callback parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| response   | `const modio::Response&` | [[ModioResponse]] object that contains the mod.io response status. |
| tags_array | `std::vector<modio::Tag> tags` | Vector containing the [[ModioTag]] objects returned. |

## Example

```c++
modio_instance.getTags(requested_mod.id, [&](const modio::Response& response, std::vector<modio::Tag> tags)
{
  if(response.code == 200)
  {
    //The tags can be browsed on the tags_array
  }
});
```

# addTags

```c++
void Instance::addTags(u32 mod_id, std::vector<std::string> tags, const std::function<void(const modio::Response& response, u32 mod_id, std::vector<modio::Tag> tags)>& callback)
```

API endpoint used: [Add Mod Tag](https://docs.mod.io/#add-mod-tag)

Adds one or more tags to a mod. Tags are supplied as a char* array.

## Function parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| mod_id     | `u32` | Mod's unique identifier. |
| tags_array | `std::vector<std::string> tags` | Vector containing the tags to be added. |
| callback   | `const std::function<void(const modio::Response& response, u32 mod_id, std::vector<modio::Tag> tags)>&` | Function called once the process finished. |

## Callback parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| response   | `const modio::Response&` | [[ModioResponse]] object that contains the mod.io response status. |
| mod_id     | `u32` | Mod's unique identifier. |
| tags_array | `std::vector<modio::Tag>` | Vector containing the resulting [[ModioTag]] objects. |

## Example

```c++
std::vector<std::string> tags;
tags.push_back("Easy");

modio_instance.addTags(requested_mod.id, tags, [&](const modio::Response& response, u32 mod_id, std::vector<modio::Tag> tags)
{
  if(response.code == 204)
  {
    //Tags successfully added
  }
});
```

# deleteTags

```c++
void Instance::deleteTags(u32 mod_id, std::vector<std::string> tags, const std::function<void(const modio::Response& response, u32 mod_id, std::vector<modio::Tag> tags)>& callback)
```

API endpoint used: [Delete Mod Tag](https://docs.mod.io/#delete-mod-tag)

Deletes one or more tags to a mod. Tags are supplied as a char* array.

## Function parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| mod_id     | `u32` | Mod's unique identifier. |
| tags_array | `std::vector<std::string>` | Vector containing the tags to be deleted. |
| callback   | `const std::function<void(const modio::Response& response, u32 mod_id, std::vector<modio::Tag> tags)>&` | Function called once the process finished. |

## Callback parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| response   | `const modio::Response&` | [[ModioResponse]] object that contains the mod.io response status. |
| mod_id     | `u32` | Mod's unique identifier. |
| tags_array | `std::vector<modio::Tag> tags)>&` | Vector containing the resulting [[ModioTag]] objects. |

## Example

```c++
std::vector<std::string> tags;
tags.push_back("Easy");

modio_instance.deleteTags(requested_mod.id, tags, [&](const modio::Response& response, u32 mod_id, std::vector<modio::Tag> tags)
{
  if(response.code == 204)
  {
    //Tags successfully deleted
  }
});
```