```c++
struct ModioModfileHandler
{
  char* path;
  char* version;
  char* changelog;
  char* active;
};
```

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | `char*` |  |
| version | `char*` |  |
| changelog | `char*` |  |
| active | `char*` |  |

# modioInitModfileHandler

```c++
void modioInitModfileHandler(ModioModfileHandler* modfile_handler)
```

| Name | Type | Description |
| ---- | ---- | ----------- |
| modfile_handler | `ModioModfileHandler*` |  |

# modioSetModfilePath

```c++
void modioSetModfilePath(ModioModfileHandler* modfile_handler, char* path)
```

| Name | Type | Description |
| ---- | ---- | ----------- |
| modfile_handler | `ModioModfileHandler*` |  |
| path | `char*` |  |

# modioSetModfileVersion

```c++
void modioSetModfileVersion(ModioModfileHandler* modfile_handler, char* version)
```

| Name | Type | Description |
| ---- | ---- | ----------- |
| modfile_handler | `ModioModfileHandler*` |  |
| version | `char*` |  |

# modioSetModfileChangelog

```c++
void modioSetModfileChangelog(ModioModfileHandler* modfile_handler, char* changelog)
```

| Name | Type | Description |
| ---- | ---- | ----------- |
| modfile_handler | `ModioModfileHandler*` |  |
| changelog | `char*` |  |

# modioSetModfileActive

```c++
void modioSetModfileActive(ModioModfileHandler* modfile_handler, bool active)
```

| Name | Type | Description |
| ---- | ---- | ----------- |
| modfile_handler | `ModioModfileHandler*` |  |
| active | `bool` |  |

# modioDeleteModfileHandler

```c++
void modioDeleteModfileHandler(ModioModfileHandler* modfile_handler)
```

| Name | Type | Description |
| ---- | ---- | ----------- |
| modfile_handler | `ModioModfileHandler*` |  |