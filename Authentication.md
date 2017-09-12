![](https://static.mod.works/v1/images/home/email.png)

# emailRequest

```c++
void modworks::emailRequest(string email, function< void(int response) > callback)
```

| Name | Type | Description |
| ---- | ---- | ----------- |
| email | string | User's email |
| callback | function< void(int response) > | Function called once the process finished |

Requests a 5-digit security code to be sent via email. [emailExchange](#email-exchange) should be called after to complete the authentication process.

**Example:**

```c++
void onEmailRequest(int result)
{
  if(result == 200)
  {
    //Email requested successfully
  }
}

[...]

modworks::emailRequest("example@mail.com",&onEmailRequest);
```

# emailExchange

```c++
void modworks::emailExchange(string security_code, function< void(int) > callback)
```

| Name | Type | Description |
| ---- | ---- | ----------- |
| security_code | string | 5-digit code sent to users via email when `emailRequest` was called |
| callback | function<void(int)> | Function called once the process finished |

Exchanges the 5-digit code for an authentication token. The token is handled internally by the SDK.

**Example:**

```c++
void onExchange(int result)
{
  if(result == 200)
  {
    //Email exchanged successfully
  }
}

[...]

modworks::emailExchange("50AD4",&onExchange);
```

# isLoggedIn

```c++
bool modworks::isLoggedIn()
```

Returns true if the user is logged in, otherwise returns false.

# logout

```c++
bool modworks::logout()
```

Logs out the user from Modworks. In order to authenticate again, [emailRequest](#emailRequest) and [emailExchange](#emailExchange) should be called.