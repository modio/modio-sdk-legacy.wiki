We authenticate users, via a simple email verification flow - which is used to generate OAuth 2 access tokens. A user can manage the tokens they have been issued via their [OAuth 2 token page](https://mod.io/oauth/widget).

# Email authentication flow

To authenticate an user, you will have to ask for their email and then for the 5-digit security code sent to their email. To do so, first call [emailRequest](#emailrequest) to send the email and then [emailExchange](#emailexchange) to exchange the security code for an access token that will be handled internally by the SDK so you won't need to deal with it.

![](https://static.mod.io/v1/images/home/email.png)

## emailRequest

```c++
void modioEmailRequest(char* email, void (*callback)(int response_code, char* message))
```

| Name | Type | Description |
| ---- | ---- | ----------- |
| email | char\* | User's email |
| callback | void (\*callback)(int response_code, char\* message) | Function called once the process finished |

Requests a 5-digit security code to be sent via email. [emailExchange](#emailexchange) should be called after to complete the authentication process.

**Example:**

```c++
void onEmailRequest(int response_code, char* message)
{
  if(response_code == 200)
  {
    //Email requested successfully
  }
}

[...]

modioEmailRequest("example@mail.com",&onEmailRequest);
```

## emailExchange

```c++
void modio::emailExchange(string security_code, function< void(int response_code, string message) > callback)
void modioEmailExchange(char* security_code, void (*callback)(int response_code, char* message))
```

| Name | Type | Description |
| ---- | ---- | ----------- |
| security_code | char\* | 5-digit code sent to users via email when `emailRequest` was called |
| callback | void (\*callback)(int response_code, char\* message) | Function called once the process finished |

Exchanges the 5-digit code for an authentication token. The token is handled internally by the SDK.

**Example:**

```c++
void onExchange(int response_code, char* message)
{
  if(response_code == 200)
  {
    //Email exchanged successfully
  }
}

[...]

modioEmailExchange("50AD4",&onExchange);
```

## isLoggedIn

```c++
bool modioIsLoggedIn()
```

Returns true if the user is logged in, otherwise returns false.

## logout

```c++
void modioLogout()
```

Logs out the user from mod.io.