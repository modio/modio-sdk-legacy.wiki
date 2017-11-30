We authenticate users via a simple email verification flow - which is used to generate OAuth 2 access tokens. A user can manage the tokens they have been issued via their [OAuth 2 token page](https://mod.io/oauth).

# Email authentication flow

To authenticate a user, you will have to ask for their email and then for the 5-digit security code sent to their email. To do so, first call [emailRequest](#emailrequest) to send the email and then [emailExchange](#emailexchange) to exchange the security code for an access token that will be handled internally by the SDK so you won't need to deal with it.

![](https://static.mod.io/v1/images/home/email.png)

# emailRequest

```c++
void emailRequest(const std::string& email, const std::function<void(const modio::Response&, const std::string&)>& callback)
```

API endpoint used: [Email Request](https://docs.mod.io/#step-1-requesting-a-security-code)

Requests a 5-digit security code to be sent via email. [emailExchange](#emailexchange) should be called after to complete the authentication process.

## Function parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| email | `const std::string&` | User's email |
| callback | `const std::function<void(const modio::Response&, const std::string&)>&` | Function called once the process finished |

## Callback parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| response | `const modio::Response&` | [[ModioResponse]] object that contains the mod.io response status |
| message | `const std::string&` | Message string returned from mod.io |

## Example

```c++
mod.emailRequest("example@mail.com", [&](const modio::Response& response, const std::string& message)
{
  if (response.code == 200)
  {
    //Authentication code successfully requested
  }
});
```

# emailExchange

```c++
bool emailExchange(const std::string& security_code, const std::function<void(const modio::Response&)>& callback)
```

API endpoint used: [Email Exchange](https://docs.mod.io/#step-2-exchanging-security-code-for-access-token)

Exchanges the 5-digit code for an authentication token. The token is handled internally by the SDK.

## Function parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| security_code | `char*` | 5-digit code sent to users via email when `emailRequest` was called |
| callback | `void (*callback)(ModioResponse* response)` | Function called once the process finished |

## Callback parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| response | `ModioResponse*` | [[ModioResponse]] object that contains the mod.io response status |

## Example

```c++
void onExchange(ModioResponse* response, char* message)
{
  if(response->code == 200)
  {
    //Email exchanged successfully
  }
}

[...]

modioEmailExchange("50AD4",&onExchange);
```

## isLoggedIn

Returns true if the user is logged in, otherwise returns false.

```c++
bool modioIsLoggedIn()
```

## logout

Logs out the user from mod.io.

```c++
void modioLogout()
```