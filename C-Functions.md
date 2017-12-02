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

## modioAddModfile

```c++
void modioAddModfile(void* object, int mod_id, ModioModfileHandler* modfile_handler, void (*callback)
(void* object, ModioResponse response, const ModioModfile& modfile));
```

Wrapped by: [[Modfiles#modioaddmodfile]]

## modioEditModfile

```c++
void modioEditModfile(void* object, int mod_id, int modfile_id, ModioModfileHandler* modfile_handler, void (*callback)(void* object, ModioResponse response, const ModioModfile& modfile));
```

Wrapped by: [[Modfiles#modioeditmodfile]]

## modioInstallModfile

```c++
void modioInstallModfile(void* object, u32 modfile_id, char* modfile_download, char* destination_path, void (*callback)(void* object, ModioResponse response, char* path));
```

Wrapped by: [[Modfiles#modioinstallmodfile]]

## modioGetModfileState

```c++
int modioGetModfileState(int modfile_id);
```

Wrapped by: [[Modfiles#modiogetmodfilestate]]

## modioGetModfileDownloadPercentage

```c++
double modioGetModfileDownloadPercentage(int modfile_id);
```

Wrapped by: [[Modfiles#modiogetmodfiledownloadpercentage]]

# Mod Methods

## modioGetMods

```c++
void modioGetMods(void* object, ModioFilter* filter, void (*callback)(void* object, ModioResponse response, ModioMod* mods, int mods_size));
```

Wrapped by: [[Mods#modiogetmods]]

## modioAddMod

```c++
void MODIO_DLL modioAddMod(void* object, ModioModHandler* mod_handler, void (*callback)(void* object, ModioResponse response, ModioMod* mod));
```

Wrapped by: [[Mods#modioaddmod]]

## modioEditMod

```c++
void MODIO_DLL modioEditMod(void* object, int mod_id, ModioModHandler* mod_handler, void (*callback)(void* object, ModioResponse response, ModioMod* mod));
```

Wrapped by: [[Mods#modioeditmod]]

## modioDeleteMod

```c++
void MODIO_DLL modioDeleteMod(void* object, int mod_id, void (*callback)(void* object, ModioResponse response, int mod_id));
```

Wrapped by: [[Mods#modiodeletemod]]

## modioSetUserModVote

```c++
void MODIO_DLL modioSetUserModVote(void* object, int mod_id, bool vote_up, void (*callback)(void* object, ModioResponse response, int mod_id));
```

Wrapped by: TODO

## modioSubscribeMod

```c++
void MODIO_DLL modioSubscribeMod(void* object, int mod_id, void (*callback)(void* object, ModioResponse response, int mod_id));
```

Wrapped by: TODO

## modioUnsubscribeMod

```c++
void MODIO_DLL modioUnsubscribeMod(void* object, int mod_id, void (*callback)(void* object, ModioResponse response, int mod_id));
```

Wrapped by: TODO

# Tag Methods

## modioGetTags

```c++
void modioGetTags(void* object, int mod_id, void (*callback)(void* object, ModioResponse response, int mod_id, ModioTag* tags_array, int tags_array_size));
```

Wrapped by: [[Tags#modiogettags]]

## modioAddTags

```c++
void modioAddTags(void* object, int mod_id, char** tags_array, int tags_array_size, void (*callback)(void* object, ModioResponse response, int mod_id, ModioTag* tags_array, int tags_array_size));
```

Wrapped by: [[Tags#modioaddtags]]

## modioDeleteTags

```c++
void modioDeleteTags(void* object, int mod_id, char** tags_array, int tags_array_size, void (*callback)(void* object, ModioResponse response, int mod_id, ModioTag* tags_array, int tags_array_size));
```

Wrapped by: [[Tags#modiodeletetags]]