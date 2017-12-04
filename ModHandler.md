Object needed to create and update [[Mods]].

# ModHandler

```c++
ModHandler::ModHandler()
```

ModHandler constructor.

# setLogoPath

```c++
void ModHandler::setLogoPath(char* logo_path)
```

| Name | Type | Description |
| ---- | ---- | ----------- |
| logo_path | `char*` | Logo local path |

# setName

```c++
void ModHandler::setName(char* name)
```

| Name | Type | Description |
| ---- | ---- | ----------- |
| name | `char*` | Name of the mod |

# setHomepage

```c++
void ModHandler::modioSetHomepage(char* homepage)
```

| Name | Type | Description |
| ---- | ---- | ----------- |
| homepage | `char*` | Mod homepage URL |

# setSummary

```c++
void ModHandler::setSummary(char* summary)
```

| Name | Type | Description |
| ---- | ---- | ----------- |
| summary | `char*` | Brief summary of the mod |

# modioSetPrice

```c++
void ModHandler::setPrice(double price)
```

| Name | Type | Description |
| ---- | ---- | ----------- |
| price | `double` | Sale price if applicable, in USD |

# setStock

```c++
void ModHandler::modioSetStock(int stock)
```

| Name | Type | Description |
| ---- | ---- | ----------- |
| stock | `int` | Artificially limit the amount of times the mod can be purchased |

# setDescription

```c++
void ModHandler::modioSetDescription(char* description)
```

| Name | Type | Description |
| ---- | ---- | ----------- |
| description | `char*` | Description of the mod |

# setMetadata

```c++
void ModHandler::setMetadata(char* metadata)
```

| Name | Type | Description |
| ---- | ---- | ----------- |
| metadata | `char*` | Metadata for the mod |

# setNameid

```c++
void ModHandler::modioSetNameid(char* nameid)
```

| Name | Type | Description |
| ---- | ---- | ----------- |
| nameid | `char*` | Unique SEO-friendly mod uri |

# setModfile

```c++
void ModHandler::modioSetModfile(int modfile)
```

| Name | Type | Description |
| ---- | ---- | ----------- |
| modfile | `int` | Modfile unique identifier |

# addTag

```c++
void ModHandler::modioAddTag(char* tag)
```

| Name | Type | Description |
| ---- | ---- | ----------- |
| tag | `char*` | Add a tag to the mod |