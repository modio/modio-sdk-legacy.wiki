Object needed to create a [[modio::Modfile]] using the [[addModfile|Modfiles#addmodfile]] method.

# ModfileCreator

```c++
ModfileCreator::ModfileCreator()
```

ModfileCreator constructor.

# setPath

```c++
void ModfileCreator::setPath(const std::string& path)
```

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | `const std::string& path` | Local mod directory path. |

# setVersion

```c++
void ModfileCreator::setVersion(const std::string& path version)
```

| Name | Type | Description |
| ---- | ---- | ----------- |
| version | `const std::string& path` | The release version this file represents. |

# setChangelog

```c++
void ModfileCreator::setChangelog(const std::string& path changelog)
```

| Name | Type | Description |
| ---- | ---- | ----------- |
| changelog | `const std::string& path` | List of all changes in this file release. |

# setActive

```c++
void ModfileCreator::setActive(bool active)
```

| Name | Type | Description |
| ---- | ---- | ----------- |
| active | `bool` | Indicates if the file is accessible to public. |

# setFilehash

```c++
void ModfileCreator::setFilehash(const std::string& filehash)
```

| Name | Type | Description |
| ---- | ---- | ----------- |
| filehash | `const std::string&` | MD5 hash of the modfile. |