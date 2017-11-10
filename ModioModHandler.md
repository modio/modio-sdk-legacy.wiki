```c++
struct ModioModHandler
{
  char* logo;
  char* name;
  char* homepage;
  char* summary;
  char* price;
  char* stock;
  char* description;
  char* metadata;
  char* nameid;
  char* modfile;
  Node* tags;
};
```

Object to be customized and uploaded used to create and update [[Mods]]. Instead of editing the struct directly, we recomend you using the [Customization functions](#Customization-Functions).

# Struct attributes

| Name | Type | Description |
| ---- | ---- | ----------- |
| logo_path | `char*` | Logo local path |
| name | `char*` | Name of the mod |
| homepage | `char*` | Mod homepage URL |
| summary | `char*` | Brief summary of the mod |
| price | `double` | Sale price if applicable, in USD |
| stock | `char*` | Artificially limit the amount of times the mod can be purchased |
| description | `char*` | Description of the mod |
| metadata | `char*` | Metadata for the mod |
| nameid | `char*` | Unique SEO-friendly mod uri |
| modfile | `char*` | Modfile unique identifier |
| tag | `Node*` | Add a tag to the mod |

# Customization functions

## modioInitModHandler

```c++
void modioInitModHandler(ModioModHandler* mod_handler)
```

| Name | Type | Description |
| ---- | ---- | ----------- |
| modfile_handler | `ModioModHandler*` | [[ModioModHandler]] object to customize |

## modioSetLogoPath

```c++
void modioSetLogoPath(ModioModHandler* mod_handler, char* logo_path)
```

| Name | Type | Description |
| ---- | ---- | ----------- |
| modfile_handler | `ModioModHandler*` | [[ModioModHandler]] object to customize |
| logo_path | `char*` | Logo local path |

## modioSetName

```c++
void modioSetName(ModioModHandler* mod_handler, char* name)
```

| Name | Type | Description |
| ---- | ---- | ----------- |
| modfile_handler | `ModioModHandler*` | [[ModioModHandler]] object to customize |
| name | `char*` | Name of the mod |

## modioSetHomepage

```c++
void modioSetHomepage(ModioModHandler* mod_handler, char* homepage)
```

| Name | Type | Description |
| ---- | ---- | ----------- |
| modfile_handler | `ModioModHandler*` | [[ModioModHandler]] object to customize |
| homepage | `char*` | Mod homepage URL |

## modioSetSummary

```c++
void modioSetSummary(ModioModHandler* mod_handler, char* summary)
```

| Name | Type | Description |
| ---- | ---- | ----------- |
| modfile_handler | `ModioModHandler*` | [[ModioModHandler]] object to customize |
| summary | `char*` | Brief summary of the mod |

## modioSetPrice

```c++
void modioSetPrice(ModioModHandler* mod_handler, double price)
```

| Name | Type | Description |
| ---- | ---- | ----------- |
| modfile_handler | `ModioModHandler*` | [[ModioModHandler]] object to customize |
| price | `double` | Sale price if applicable, in USD |

## modioSetStock

```c++
void modioSetStock(ModioModHandler* mod_handler, int stock)
```

| Name | Type | Description |
| ---- | ---- | ----------- |
| modfile_handler | `ModioModHandler*` | [[ModioModHandler]] object to customize |
| stock | `int` | Artificially limit the amount of times the mod can be purchased |

## modioSetDescription

```c++
void modioSetDescription(ModioModHandler* mod_handler, char* description)
```

| Name | Type | Description |
| ---- | ---- | ----------- |
| modfile_handler | `ModioModHandler*` | [[ModioModHandler]] object to customize |
| description | `char*` | Description of the mod |

## modioSetMetadata

```c++
void modioSetMetadata(ModioModHandler* mod_handler, char* metadata)
```

| Name | Type | Description |
| ---- | ---- | ----------- |
| modfile_handler | `ModioModHandler*` | [[ModioModHandler]] object to customize |
| metadata | `char*` | Metadata for the mod |

## modioSetNameid

```c++
void modioSetNameid(ModioModHandler* mod_handler, char* nameid)
```

| Name | Type | Description |
| ---- | ---- | ----------- |
| modfile_handler | `ModioModHandler*` | [[ModioModHandler]] object to customize |
| nameid | `char*` | Unique SEO-friendly mod uri |

## modioSetModfile

```c++
void modioSetModfile(ModioModHandler* mod_handler, int modfile)
```

| Name | Type | Description |
| ---- | ---- | ----------- |
| modfile_handler | `ModioModHandler*` | [[ModioModHandler]] object to customize |
| modfile | `int` | Modfile unique identifier |

## modioAddTag

```c++
void modioAddTag(ModioModHandler* mod_handler, char* tag)
```

| Name | Type | Description |
| ---- | ---- | ----------- |
| modfile_handler | `ModioModHandler*` | [[ModioModHandler]] object to customize |
| tag | `char*` | Add a tag to the mod |

## modioFreeModHandler

```c++
void modioFreeModHandler(ModioModHandler* mod_handler)
```

| Name | Type | Description |
| ---- | ---- | ----------- |
| modfile_handler | `ModioModHandler*` | [[ModioModHandler]] object to customize |