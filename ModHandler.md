Object needed to create and update [[Mods]].

# Functions

## ModHandler::ModHandler()

```c++
ModHandler::ModHandler()
```

ModHandler constructor.

## ModHandler::setLogoPath

```c++
void ModHandler::setLogoPath(char* logo_path)
```

| Name | Type | Description |
| ---- | ---- | ----------- |
| logo_path | `char*` | Logo local path |

## ModHandler::setName

```c++
void ModHandler::setName(char* name)
```

| Name | Type | Description |
| ---- | ---- | ----------- |
| name | `char*` | Name of the mod |

## ModHandler::setHomepage

```c++
void modioSetHomepage(char* homepage)
```

| Name | Type | Description |
| ---- | ---- | ----------- |
| homepage | `char*` | Mod homepage URL |

## ModHandler::setSummary

```c++
void ModHandler::setSummary(char* summary)
```

| Name | Type | Description |
| ---- | ---- | ----------- |
| summary | `char*` | Brief summary of the mod |

## modioSetPrice

```c++
void ModHandler::setPrice(double price)
```

| Name | Type | Description |
| ---- | ---- | ----------- |
| price | `double` | Sale price if applicable, in USD |

## ModHandler::setStock

```c++
void modioSetStock(int stock)
```

| Name | Type | Description |
| ---- | ---- | ----------- |
| stock | `int` | Artificially limit the amount of times the mod can be purchased |

## ModHandler::setDescription

```c++
void modioSetDescription(char* description)
```

| Name | Type | Description |
| ---- | ---- | ----------- |
| description | `char*` | Description of the mod |

## ModHandler::setMetadata

```c++
void ModHandler::setMetadata(char* metadata)
```

| Name | Type | Description |
| ---- | ---- | ----------- |
| metadata | `char*` | Metadata for the mod |

## ModHandler::setNameid

```c++
void modioSetNameid(char* nameid)
```

| Name | Type | Description |
| ---- | ---- | ----------- |
| nameid | `char*` | Unique SEO-friendly mod uri |

## ModHandler::setModfile

```c++
void modioSetModfile(int modfile)
```

| Name | Type | Description |
| ---- | ---- | ----------- |
| modfile | `int` | Modfile unique identifier |

## ModHandler::addTag

```c++
void modioAddTag(char* tag)
```

| Name | Type | Description |
| ---- | ---- | ----------- |
| tag | `char*` | Add a tag to the mod |