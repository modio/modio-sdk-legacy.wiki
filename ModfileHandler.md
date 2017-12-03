Object needed to create and update [[Modfiles]].

# Functions

## ModfileHandler::ModfileHandler()

```c++
ModfileHandler::ModfileHandler()
```

ModfileHandler constructor.

## setModfilePath

```c++
void ModfileHandler::setModfilePath(char* path)
```

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | `char*` | Local modfile path |

## ModfileHandler::setModfileVersion

```c++
void ModfileHandler::setModfileVersion(char* version)
```

| Name | Type | Description |
| ---- | ---- | ----------- |
| version | `char*` | The release version this file represents |

## ModfileHandler::setModfileChangelog

```c++
void ModfileHandler::setModfileChangelog(char* changelog)
```

| Name | Type | Description |
| ---- | ---- | ----------- |
| changelog | `char*` | List of all changes in this file release |

## ModfileHandler::setModfileActive

```c++
void ModfileHandler::setModfileActive(bool active)
```

| Name | Type | Description |
| ---- | ---- | ----------- |
| active | `bool` | Indicates if the file is accessible to public |

## ModfileHandler::deleteModfileHandler

```c++
void ModfileHandler::deleteModfileHandler(ModioModfileHandler* modfile_handler)
```
