Object needed to create and update [[Modfiles]].

# ModfileHandler

```c++
ModfileHandler::ModfileHandler()
```

ModfileHandler constructor.

# setModfilePath

```c++
void ModfileHandler::setPath(const std::string& path)
```

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | `const std::string& path` | Local modfile path |

# setModfileVersion

```c++
void ModfileHandler::setVersion(const std::string& path version)
```

| Name | Type | Description |
| ---- | ---- | ----------- |
| version | `const std::string& path` | The release version this file represents |

# setModfileChangelog

```c++
void ModfileHandler::setChangelog(const std::string& path changelog)
```

| Name | Type | Description |
| ---- | ---- | ----------- |
| changelog | `const std::string& path` | List of all changes in this file release |

# setModfileActive

```c++
void ModfileHandler::setActive(bool active)
```

| Name | Type | Description |
| ---- | ---- | ----------- |
| active | `bool` | Indicates if the file is accessible to public |
