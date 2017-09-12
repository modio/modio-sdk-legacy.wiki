![](https://static.mod.works/v1/images/home/email.png)

# Email Request

```c++
void modworks::emailRequest(string email, function< void(int response) > callback)
```

| Name | Type | Description |
| ---- | ---- | ----------- |
| email | string | User's email for login |
| callback | function< void(int response) > | Function to be called once the process finished |

Requests a 5-digit security code to be sent via email. Once the user inserts the code `emailExchange` function should be called after to complete the authentication process.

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

# Email Exchange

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