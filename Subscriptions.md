# subscribeMod

```c++
void Instance::subscribeMod(u32 mod_id, const std::function<void(const modio::Response& response, const modio::Mod& mod)>& callback);
```

Subscribe the authenticated user to a corresponding mod.

## Function parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| mod_id   | `u32` | Mod's unique identifier. |
| callback | `const std::function<void(const modio::Response& response, const modio::Mod& mod)>&` | Function called once the process finished. |

## Callback parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| response | `const modio::Response&` | [[Response]] object that contains the mod.io response status. |
| mod      | `const modio::Mod&` | [[Mod]] object the user just subscribed to. |

## Example

```c++
modio_instance.subscribeMod(mod_id, [&](const modio::Response& response, const modio::Mod& mod)
{
  if(response.code == 201)
  {
    //Subscribed to mod successfully
  }
});
```

# subscribeMod

```c++
void Instance::unsubscribeMod(u32 mod_id, const std::function<void(const modio::Response& response)>& callback);
```

Unsubscribe the authenticated user from the corresponding mod.

## Function parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| mod_id   | `u32` | Mod's unique identifier. |
| callback | `const std::function<void(const modio::Response& response)>&` | Function called once the process finished. |

## Callback parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| response | `const modio::Response&` | [[Response]] object that contains the mod.io response status. |

## Example

```c++
modio_instance.unsubscribeMod(mod_id, [&](const modio::Response& response)
{
  if(response.code == 204)
  {
    //Unsubscribed from mod successfully
  }
});
```