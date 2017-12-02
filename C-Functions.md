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

# Media Functions

## modioDownloadImage

```c++
void MODIO_DLL modioDownloadImage(void* object, char* image_url, char* path, void (*callback)(void* object, ModioResponse response, char* path));
```
Wrapped by: [[Media#modiodownloadimage]]

## modioEditModLogo

```c++
void MODIO_DLL modioEditModLogo(void* object, int mod_id, char* path, void (*callback)(void* object, ModioResponse response, int mod_id));
```

Wrapped by: [[Media#modioeditmodlogo]]

# Modfile Methods

# modioAddModfile

```c++
void modioAddModfile(void* object, int mod_id, ModioModfileHandler* modfile_handler, void (*callback)
(void* object, ModioResponse response, const ModioModfile& modfile));
```

Wrapped by: [[Modfiles#modioaddmodfile]]

# modioEditModfile

```c++
void modioEditModfile(void* object, int mod_id, int modfile_id, ModioModfileHandler* modfile_handler, void (*callback)(void* object, ModioResponse response, const ModioModfile& modfile));
```

Wrapped by: [[Modfiles#modioeditmodfile]]

# modioInstallModfile

```c++
void modioInstallModfile(void* object, u32 modfile_id, char* modfile_download, char* destination_path, void (*callback)(void* object, ModioResponse response, char* path));
```

Wrapped by: [[Modfiles#modioinstallmodfile]]

# modioGetModfileState

```c++
int modioGetModfileState(int modfile_id);
```

Wrapped by: [[Modfiles#modiogetmodfilestate]]

# modioGetModfileDownloadPercentage

```c++
double modioGetModfileDownloadPercentage(int modfile_id);
```

Wrapped by: [[Modfiles#modiogetmodfiledownloadpercentage]]