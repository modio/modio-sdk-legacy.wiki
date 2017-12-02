# Authentication Functions

## modioEmailRequest

```c++
void modioEmailRequest(void* object, char* email, void (*callback)(void* object, ModioResponse response, char* message));
```

Wrapped by: [[User Authentication#emailrequest]]

## modioEmailExchange

```c++
void modioEmailExchange(void* object, char* security_code, void (*callback)(void* object, ModioResponse response));
```
Wrapped by: [[User Authentication#emailexchange]]

## modioIsLoggedIn

```c++
bool modioIsLoggedIn();
```

Wrapped by: [[User Authentication#isloggedin]]

## modioLogout

```c++
void modioLogout();
```

Wrapped by: [[User Authentication#logout]]