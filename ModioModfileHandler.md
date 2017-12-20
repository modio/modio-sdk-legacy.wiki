Object needed to create and update [[Modfiles (C compatible)]]. Instead of editing the struct directly, we recommend you to customize it using the ModioModfileHandler [functions](#functions).

```c++
struct ModioModfileHandler
{
  char* path;
  char* version;
  char* changelog;
  char* active;
};
```

# Struct attributes

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | `char*` | Local modfile path |
| version | `char*` | The release version this file represents |
| changelog | `char*` | List of all changes in this file release |
| active | `char*` | Indicates if the file is accessible to public |

# Functions

## modioInitModfileHandler

```c++
void modioInitModfileHandler(ModioModfileHandler* modfile_handler)
```

| Name | Type | Description |
| ---- | ---- | ----------- |
| modfile_handler | `ModioModfileHandler*` | [[ModioModfileHandler]] object to customize |

## modioSetModfilePath

```c++
void modioSetModfilePath(ModioModfileHandler* modfile_handler, char* path)
```

| Name | Type | Description |
| ---- | ---- | ----------- |
| modfile_handler | `ModioModfileHandler*` | [[ModioModfileHandler]] object to customize |
| path | `char*` | Local modfile path |

## modioSetModfileVersion

```c++
void modioSetModfileVersion(ModioModfileHandler* modfile_handler, char* version)
```

| Name | Type | Description |
| ---- | ---- | ----------- |
| modfile_handler | `ModioModfileHandler*` | [[ModioModfileHandler]] object to customize |
| version | `char*` | The release version this file represents |

## modioSetModfileChangelog

```c++
void modioSetModfileChangelog(ModioModfileHandler* modfile_handler, char* changelog)
```

| Name | Type | Description |
| ---- | ---- | ----------- |
| modfile_handler | `ModioModfileHandler*` | [[ModioModfileHandler]] object to customize |
| changelog | `char*` | List of all changes in this file release |

## modioSetModfileActive

```c++
void modioSetModfileActive(ModioModfileHandler* modfile_handler, bool active)
```

| Name | Type | Description |
| ---- | ---- | ----------- |
| modfile_handler | `ModioModfileHandler*` | [[ModioModfileHandler]] object to customize |
| active | `bool` | Indicates if the file is accessible to public |

## modioDeleteModfileHandler

```c++
void modioDeleteModfileHandler(ModioModfileHandler* modfile_handler)
```

| Name | Type | Description |
| ---- | ---- | ----------- |
| modfile_handler | `ModioModfileHandler*` | [[ModioModfileHandler]] object to customize |