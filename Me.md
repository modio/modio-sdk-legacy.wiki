# getAuthenticatedUser

```c++
void Instance::getAuthenticatedUser(const std::function<void(const modio::Response& response, const modio::User& user)>& callback);
```

API endpoint used: [Get Authenticated User](https://docs.mod.io/#get-authenticated-user)

Get the authenticated user details. Successful request will return a [[User]] Object.

## Function parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| callback | `const std::function<void(const modio::Response& response, const modio::User& user)>&` | Function called once the process finished. |

## Callback parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| response | `const modio::Response&` | [[Response]] object that contains the mod.io response status. |
| mod      | `const modio::User& user` | Returned [[User]]. |

## Example

```c++
modio_instance.getAuthenticatedUser([&](const modio::Response& response, const modio::User& user)
{
  if(response.code == 200)
  {
    //Mod successfully retrieved
  }
});
```

# getUserSubscriptions

```c++
void Instance::getUserSubscriptions(modio::FilterCreator& filter, const std::function<void(const modio::Response& response, const std::vector<modio::Mod> & mods)>& callback);
```

API endpoint used: [Get User Subscriptions](https://docs.mod.io/#get-user-subscriptions)

Get all mod's the authenticated user is subscribed to. 

## Function parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| filter_creator | `modio::FilterCreator&` | [[FilterCreator]] object to be customized. |
| callback       | `const std::function<void(const modio::Response& response, const std::vector<modio::Mod>& mods)>&` | Function called once the process finished. |

## Callback parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| response | `const modio::Response&` | [[Response]] object that contains the mod.io response status. |
| mods     | `const std::vector<modio::Mod>&` | Vector containing the returned mods. |

## Example

```c++
modio::FilterCreator filter_creator;
filter_creator.setFilterLimit(3);

modio_instance.getUserSubscriptions(filter, [&](const modio::Response& response, const std::vector<modio::Mod> & mods)
{
  if(response.code == 200)
  {
    //User subscriptions successfully retrieved
  }
});
```


