Object needed to create and update [[Mods]].

# ModHandler

```c++
ModHandler::ModHandler()
```

ModHandler constructor.

# setLogoPath

```c++
void ModHandler::setLogoPath(const std::string& logo_path)
```

| Name | Type | Description |
| ---- | ---- | ----------- |
| logo_path | `const std::string&` | Logo local path. |

# setName

```c++
void ModHandler::setName(const std::string& name)
```

| Name | Type | Description |
| ---- | ---- | ----------- |
| name | `const std::string&` | Name of the mod. |

# setHomepage

```c++
void ModHandler::setHomepage(const std::string& homepage)
```

| Name | Type | Description |
| ---- | ---- | ----------- |
| homepage | `const std::string&` | Mod homepage URL. |

# setSummary

```c++
void ModHandler::setSummary(const std::string& summary)
```

| Name | Type | Description |
| ---- | ---- | ----------- |
| summary | `const std::string&` | Brief summary of the mod. |

# setPrice

```c++
void ModHandler::setPrice(double price)
```

| Name | Type | Description |
| ---- | ---- | ----------- |
| price | `double` | Sale price if applicable, in USD. |

# setStock

```c++
void ModHandler::setStock(u32 stock)
```

| Name | Type | Description |
| ---- | ---- | ----------- |
| stock | `u32` | Artificially limit the amount of times the mod can be purchased. |

# setDescription

```c++
void ModHandler::setDescription(const std::string& description)
```

| Name | Type | Description |
| ---- | ---- | ----------- |
| description | `const std::string&` | Description of the mod. |

# setMetadata

```c++
void ModHandler::setMetadata(const std::string& metadata)
```

| Name | Type | Description |
| ---- | ---- | ----------- |
| metadata | `const std::string&` | Metadata for the mod. |

# setNameid

```c++
void ModHandler::setNameid(const std::string& nameid)
```

| Name | Type | Description |
| ---- | ---- | ----------- |
| nameid | `const std::string&` | Unique SEO-friendly mod uri. |

# setModfile

```c++
void ModHandler::setModfile(u32 modfile)
```

| Name | Type | Description |
| ---- | ---- | ----------- |
| modfile | `u32` | Modfile unique identifier. |

# addTag

```c++
void ModHandler::addTag(const std::string& tag)
```

| Name | Type | Description |
| ---- | ---- | ----------- |
| tag | `const std::string&` | Add a tag to the mod. |