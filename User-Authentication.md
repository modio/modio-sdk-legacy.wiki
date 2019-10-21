We authenticate users via a simple email verification flow - which is used to generate OAuth 2 access tokens. A user can manage the tokens they have been issued via their [OAuth 2 token page](https://mod.io/oauth).

# Email authentication flow

Authentication occurs by asking for their email and then for the 5-digit security code sent to their email. To do so, first call [emailRequest](#emailrequest) to send the email and then [emailExchange](#emailexchange) to exchange the security code for an access token that will be handled internally by the SDK so you won't need to deal with it.

![](https://static.mod.io/v1/images/home/email.png)

# emailRequest

```c++
void Instance::emailRequest(const std::string& email, const std::function<void(const modio::Response&, const std::string&)>& callback)
```

API endpoint used: [Email Request](https://docs.mod.io/#step-1-requesting-a-security-code)

Requests a 5-digit security code to be sent via email. [emailExchange](#emailexchange) should be called after to complete the authentication process.

## Function parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| email    | `const std::string&` | User's email. |
| callback | `const std::function<void(const modio::Response&, const std::string&)>&` | Function called once the process finished. |

## Callback parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| response | `const modio::Response&` | [[modio::Response]] object that contains the mod.io response status. |

## Example

```c++
modio_instance.emailRequest("example@mail.com", [&](const modio::Response& response)
{
  if (response.code == 200)
  {
    //Authentication code successfully requested
  }
});
```

# emailExchange

```c++
void Instance::emailExchange(const std::string& security_code, const std::function<void(const modio::Response&)>& callback)
```

API endpoint used: [Email Exchange](https://docs.mod.io/#step-2-exchanging-security-code-for-access-token)

Exchanges the 5-digit code for an authentication token. The token is handled internally by the SDK.

## Function parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| security_code | `const std::string&` | 5-digit code sent to users via email when `emailRequest` was called. |
| callback      | `const std::function<void(const modio::Response&)>&` | Function called once the process finished. |

## Callback parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| response | `const modio::Response&` | [[modio::Response]] object that contains the mod.io response status. |

## Example

```c++
modio_instance.emailExchange("50AD4", [&](const modio::Response& response)
{
  if (response.code == 200)
  {
    //Email exchanged successfully
  }
});
```

# authenticateViaToken

```c++
void Instance::authenticateViaToken(const std::string &access_token);
```

Authenticates the user by providing a valid mod.io token directly.

## Function parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| access_token | `const std::string&` | mod.io user authentication token. |

## Example

```c++
modio_instance.authenticateViaToken("eykger...lkw421");
```

# isLoggedIn

Returns true if the user is logged in, otherwise returns false.

```c++
bool Instance::isLoggedIn()
```

# getCurrentUser

Returns a [[modio::User]] object corresponding to the current user logged in.

```c++
modio::User Instance::getCurrentUser()
```

## Example

```c++
if(modio_instance.isLoggedIn())
{
  std::cout << "Logged in as " << modio_instance.getCurrentUser().username << std::endl;
}else
{
  std::cout << "You are not logged in." << std::endl;    
}
```

# logout

Logs out the user from mod.io.

```c++
void Instance::logout()
```