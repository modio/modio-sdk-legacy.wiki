# getMods

```c++
void Instance::getMods(modio::Filter& filter, const std::function<void(const modio::Response& response, const std::vector<modio::Mod> & mods)>& callback);
```

API endpoint used: [Get All Mods](https://docs.mod.io/#get-all-mods)

Browse mods on mod.io, can be filtered using the [[FilterHandler]] handle.

## Function parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| filter   | `modio::Filter& filter` | [[FilterHandler]] object to be customized. |
| callback | `const std::function<void(const modio::Response& response, const std::vector<modio::Mod> & mods)>&` | Function called once the process finished. |

## Callback parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| response | `const modio::Response&` | [[Response]] object that contains the mod.io response status. |
| mods     | `const std::vector<modio::Mod>` | Vector containing the returned mods. |

## Example

```c++
modio::Filter filter;
filter.setFilterLimit(3);
filter.addFilterLikeField("name", "Example Mod");
filter.addFilterLikeField("description", "This mod description was added via the SDK examples. This mod description was added via the SDK examples.");

modio_instance.getMods(filter, [&](const modio::Response& response, const std::vector<modio::Mod> & mods)
{
  if(response.code == 200)
  {
    //Mod data successfully retrieved
  }
});
```

# getUserMods

```c++
void Instance::getUserMods(modio::Filter& filter, const std::function<void(const modio::Response& response, const std::vector<modio::Mod> & mods)>& callback);
```

API endpoint used: [Get User Mods](https://docs.mod.io/#get-user-mods)

Get all mods the authenticated user added or is a team member of, can be filtered using the [[FilterHandler]] handle.

## Function parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| filter   | `modio::Filter& filter` | [[FilterHandler]] object to be customized. |
| callback | `const std::function<void(const modio::Response& response, const std::vector<modio::Mod> & mods)>&` | Function called once the process finished. |

## Callback parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| response | `const modio::Response&` | [[Response]] object that contains the mod.io response status. |
| mods     | `const std::vector<modio::Mod>` | Vector containing the returned mods. |

## Example

```c++
modio::Filter filter;
filter.setFilterLimit(3);
filter.addFilterLikeField("name", "Example Mod");
filter.addFilterLikeField("description", "This mod description was added via the SDK examples. This mod description was added via the SDK examples.");

modio_instance.getUserMods(filter, [&](const modio::Response& response, const std::vector<modio::Mod> & mods)
{
  if(response.code == 200)
  {
    //Mod data successfully retrieved
  }
});
```

# getMod

```c++
void Instance::getMod(u32 mod_id, const std::function<void(const modio::Response& response, const modio::Mod& mod)>& callback);
```

API endpoint used: [Get Mod](https://docs.mod.io/#get-mod)

Get a mod by providing its id.

## Function parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| mod_id   | `u32` | Mod's unique identifier. |
| callback | `const std::function<void(const modio::Response& response, const modio::Mod& mod)>&` | Function called once the process finished. |

## Callback parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| response | `const modio::Response&` | [[Response]] object that contains the mod.io response status. |
| mod     | `const modio::Mod& mod` | Returned mod. |

## Example

```c++
modio_instance.getMod(mod_id, [&](const modio::Response& response, const modio::Mod& mod)
{
  if(response.code == 200)
  {
    //Mod successfully retrieved
  }
});
```

# addMod

```c++
void Instance::addMod(modio::ModHandler& mod_handler, const std::function<void(const modio::Response& response, const modio::Mod& mod)>& callback)
```

API endpoint used: [Add Mod](https://docs.mod.io/#add-mod)

Adds a new Mod to mod.io. Use the [[ModHandler]] to set the mods fields before uploading.

## Function parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| mod_handler  | `modio::ModHandler&` | [[ModHandler]] object containing the data that will be added. |
| callback     | `const std::function<void(const modio::Response& response, const modio::Mod& mod)>&` | Function called once the process finished. |

## Calback parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| response | `const modio::Response&` | [[Response]] object that contains the mod.io response status. |
| mod      | `const modio::Mod&` | Resulting [[Mod]] object. |

## Example

```c++
modio::ModHandler mod_handler;
mod_handler.setLogoPath("ModExample/logo.png");
mod_handler.setName("Example Mod Test30");
mod_handler.setHomepage("http://www.webpage.com");
mod_handler.setSummary("Mod added via the SDK examples. Mod added via the SDK examples. Mod added via the SDK examples. Mod added via the SDK examples. Mod added via the SDK examples. Mod added via the SDK examples.");
mod_handler.addTag("Easy");
mod_handler.addTag("Medium");

modio_instance.addMod(mod_handler, [&](const modio::Response& response, const modio::Mod& mod)
{
  if(response.code == 201)
  {
    //Mod successfully added
  }
});
```

# editMod

```c++
void Instance::editMod(u32 mod_id, modio::ModHandler& mod_handler, const std::function<void(const modio::Response& response, const modio::Mod& mod)>& callback)
```

API endpoint used: [Edit Mod](https://docs.mod.io/#edit-mod)

Updates the details of a corresponding mod. TODO explain the media functions

## Function parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| mod_id      | `u32` | Mod's unique identifier. |
| mod_handler | `modio::ModHandler&` | [[ModHandler]] object containing the data that will be edited. |
| callback    | `const std::function<void(const modio::Response& response, const modio::Mod& mod)>&` | Function called once the process finished. |

## Callback parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| response | `const modio::Response&` | [[Response]] object that contains the mod.io response status. |
| mod      | `const modio::Mod&` | Resulting [[Mod]] object. |

## Example

```c++
modio::ModHandler mod_handler;
mod_handler.setLogoPath("ModExample/logo.png");
mod_handler.setName("Update Example");
mod_handler.setHomepage("http://www.updated.com");
mod_handler.setSummary("Mod updated via the SDK examples. Mod updated via the SDK examples. Mod updated via the SDK examples. Mod updated via the SDK examples. Mod updated via the SDK examples. Mod updated via the SDK examples.");
mod_handler.addTag("Easy");
modio_instance.editMod(requested_mod.id, mod_handler, [&](const modio::Response& response, const modio::Mod& mod)
{
  if(response.code == 200)
  {
    //Mod edited successfully
  }
});
```

# deleteMod

```c++
void Instance::deleteMod(u32 mod_id, const std::function<void(const modio::Response& response, u32 mod_id)>& callback)
```

API endpoint used: [Delete Mod](https://docs.mod.io/#delete-mod)

Deletes a mod profile.

## Function parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| mod_id   | `u32` | Mod's unique identifier. |
| callback | `const std::function<void(const modio::Response& response, u32 mod_id)>&` | Function called once the process finished. |

## Callback parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| response | `const modio::Response&` | [[Response]] object that contains the mod.io response status. |
| mod      | `u32` | Deleted mod id. |

## Example

```c++
modio_instance.deleteMod(requested_mod.id, [&](const modio::Response& response, u32 mod_id)
{
  if(response.code == 204)
  {
    //Mod deleted successfully
  }
});
```