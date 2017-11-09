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

# modioInitModHandler

```c++
void modioInitModHandler(ModioModHandler* mod_handler)
```

| Name | Type | Description |
| ---- | ---- | ----------- |
| modfile_handler | `ModioModfileHandler*` |  |

# modioSetLogoPath

```c++
void modioSetLogoPath(ModioModHandler* mod_handler, char* logo_path)
```

| Name | Type | Description |
| ---- | ---- | ----------- |
| modfile_handler | `ModioModfileHandler*` |  |
| logo_path | `char*` |  |

# modioSetName

```c++
void modioSetName(ModioModHandler* mod_handler, char* name)
```

| Name | Type | Description |
| ---- | ---- | ----------- |
| modfile_handler | `ModioModfileHandler*` |  |
| name | `char*` |  |

# modioSetHomepage

```c++
void modioSetHomepage(ModioModHandler* mod_handler, char* homepage)
```

| Name | Type | Description |
| ---- | ---- | ----------- |
| modfile_handler | `ModioModfileHandler*` |  |
| homepage | `char*` |  |

# modioSetSummary

```c++
void modioSetSummary(ModioModHandler* mod_handler, char* summary)
```

| Name | Type | Description |
| ---- | ---- | ----------- |
| modfile_handler | `ModioModfileHandler*` |  |
| summary | `char*` |  |

# modioSetPrice

```c++
void modioSetPrice(ModioModHandler* mod_handler, double price)
```

| Name | Type | Description |
| ---- | ---- | ----------- |
| modfile_handler | `ModioModfileHandler*` |  |
| price | `double` |  |

# modioSetStock

```c++
void modioSetStock(ModioModHandler* mod_handler, int stock)
```

| Name | Type | Description |
| ---- | ---- | ----------- |
| modfile_handler | `ModioModfileHandler*` |  |
| stock | `int` |  |

# modioSetDescription

```c++
void modioSetDescription(ModioModHandler* mod_handler, char* description)
```

| Name | Type | Description |
| ---- | ---- | ----------- |
| modfile_handler | `ModioModfileHandler*` |  |
| description | `char*` |  |

# modioSetMetadata

```c++
void modioSetMetadata(ModioModHandler* mod_handler, char* metadata)
```

| Name | Type | Description |
| ---- | ---- | ----------- |
| modfile_handler | `ModioModfileHandler*` |  |
| metadata | `char*` |  |

# modioSetNameid

```c++
void modioSetNameid(ModioModHandler* mod_handler, char* nameid)
```

| Name | Type | Description |
| ---- | ---- | ----------- |
| modfile_handler | `ModioModfileHandler*` |  |
| nameid | `char*` |  |

# modioSetModfile

```c++
void modioSetModfile(ModioModHandler* mod_handler, int modfile)
```

| Name | Type | Description |
| ---- | ---- | ----------- |
| modfile_handler | `ModioModfileHandler*` |  |
| modfile | `int` |  |

# modioAddTag

```c++
void modioAddTag(ModioModHandler* mod_handler, char* tag)
```

| Name | Type | Description |
| ---- | ---- | ----------- |
| modfile_handler | `ModioModfileHandler*` |  |
| tag | `char*` |  |

# modioFreeModHandler

```c++
void modioFreeModHandler(ModioModHandler* mod_handler)
```

| Name | Type | Description |
| ---- | ---- | ----------- |
| modfile_handler | `ModioModfileHandler*` |  |