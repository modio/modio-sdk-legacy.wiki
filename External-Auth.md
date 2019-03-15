# External authentication flow

![](https://docs.mod.io/images/ticket.png)

# galaxyAuth

```c++
void Instance::galaxyAuth(const std::string &appdata, const std::function<void(const modio::Response &)> &callback)
```

API endpoint used: [Authenticate via GOG Galaxy](https://docs.mod.io/#authenticate-via-gog-galaxy)

Request an access token on behalf of a GOG Galaxy user. To use this functionality you must supply your games encrypted app ticket key supplied by GOG Galaxy, in the Edit > Options page of your games profile on mod.io.

## Function parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| appdata  | `const std::string&` | The GOG Galaxy users Encrypted App Ticket provided by the GOG Galaxy SDK. |
| callback | `const std::function<void(const modio::Response&)>&` | Function called once the process finished. |

## Callback parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| response | `const modio::Response&` | [[modio::Response]] object that contains the mod.io response status. |

## Example

```c++
modio_instance.galaxyAuth(appdata, [&](const modio::Response &response)
{
  if (response.code == 200)
  {
    //Successful Galaxy authentication
  }
});
```

# steamAuth

```c++
void Instance::steamAuth(const unsigned char* rgubTicket, u32 cubTicket, const std::function<void(const modio::Response &)> &callback)
```

API endpoint used: [Authenticate via Steam](https://docs.mod.io/#authenticate-via-steam)

Request an access token on behalf of a Steam user. To use this functionality you must supply your games encrypted app ticket key supplied by Steamworks, in the Edit > Options page of your games profile on mod.io.

## Function parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| rgubTicket | `const unsigned char*` | The Steam Encrypted App Ticket provided by the Steamworks SDK. |
| cubTicket  | `u32` | The Steam Encrypted App Ticket size provided by the Steamworks SDK. |
| callback   | `const std::function<void(const modio::Response&)>&` | Function called once the process finished. |

## Callback parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| response | `const modio::Response&` | [[modio::Response]] object that contains the mod.io response status. |

## Example

```c++
modio_instance.steamAuth(rgubTicket, cubTicket, [&](const modio::Response &response)
{
  if (response.code == 200)
  {
    //Successful Steam authentication
  }
});
```