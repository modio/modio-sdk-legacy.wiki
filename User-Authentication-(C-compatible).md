# modioEmailRequest

```c++
void modioEmailRequest(void* object, char* email, void (*callback)(void* object, ModioResponse response));
```

API endpoint used: [Email Request](https://docs.mod.io/#step-1-requesting-a-security-code)

C++ wrapper: [[User Authentication#emailrequest]]

Requests a 5-digit security code to be sent via email. [emailExchange](#emailexchange) should be called after to complete the authentication process.

## Function parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| object   | `void*` | Context parameter. |
| email    | `char*` | User's email. |
| callback | `void (*callback)(void* object, ModioResponse response)` | Function called once the process finished. |

## Callback parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| object   | `void*` | Context parameter. |
| response | `ModioResponse` | [[ModioResponse]] object that contains the mod.io response status. |

## Example

```c++
void onEmailRequest(void* object, ModioResponse response)
{
  if(response.code == 200)
  {
    //Email requested successfully
  }
}

[...]

modioEmailRequest(NULL,"example@mail.com",&onEmailRequest);
```

# modioEmailExchange

```c++
void modioEmailExchange(void* object, char* security_code, void (*callback)(void* object, ModioResponse response));
```

API endpoint used: [Email Exchange](https://docs.mod.io/#step-2-exchanging-security-code-for-access-token)

C++ wrapper: [[User Authentication#emailexchange]]

Exchanges the 5-digit code for an authentication token. The token is handled internally by the SDK.

## Function parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| object        | `void*` | Context parameter. |
| security_code | `char*` | 5-digit code sent to users via email when `emailRequest` was called. |
| callback      | `void (*callback)(void* object, ModioResponse response)` | Function called once the process finished. |

## Callback parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| response | `ModioResponse` | [[ModioResponse]] object that contains the mod.io response status |

## Example

```c++
void onExchange(void* object, ModioResponse response)
{
  if(response.code == 200)
  {
    //Code exchanged successfully
  }
}

[...]

modioEmailExchange(NULL, "5UI23", &onExchange);
```

# modioAuthenticateViaToken

```c++
void modioAuthenticateViaToken(char const* access_token);
```

C++ wrapper: [[User Authentication#authenticateviatoken]]

Authenticates the user by providing a valid mod.io token directly.

## Function parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| access_token | `char const*` | mod.io user authentication token. |

## Example

```c++
modioAuthenticateViaToken("eykger...lkw421");
```

# modioIsLoggedIn

```c++
bool modioIsLoggedIn();
```

C++ wrapper: [[User Authentication#isloggedin]]

Returns true if the user is logged in, otherwise returns false.

# modioGetCurrentUser

```c++
const struct ModioUser modioGetCurrentUser();
```

Returns a [[ModioUser]] object corresponding to the current user logged in.

## Example

```c++
if(modioIsLoggedIn())
{
    printf("Logged in as %s\n", modioGetCurrentUser().username);
}else
{
  printf("You are not logged in.\n");    
}
```

# modioLogout

```c++
void modioLogout();
```
C++ wrapper: [[User Authentication#logout]]

Logs out the user from mod.io.