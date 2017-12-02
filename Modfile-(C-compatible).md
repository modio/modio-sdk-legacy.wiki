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