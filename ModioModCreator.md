Object needed to create and update [[Mods (C compatible)]]. Instead of editing the struct directly, we recommend you customize it using the ModioModCreator [functions](#functions).

```c++
struct ModioModCreator
{
  char* logo;
  char* name;
  char* homepage;
  char* summary;
  char* description;
  char* metadata_blob;
  char* name_id;
  char* modfile;
  ModioListNode* tags;
};
```

# Struct attributes

| Name | Type | Description |
| ---- | ---- | ----------- |
| logo_path | `char*` | Logo local path |
| name | `char*` | Name of the mod |
| homepage | `char*` | Mod homepage URL |
| summary | `char*` | Brief summary of the mod |
| description | `char*` | Description of the mod |
| metadata_blob | `char*` | Metadata for the mod |
| name_id | `char*` | Unique SEO-friendly mod uri |
| modfile | `char*` | Modfile unique identifier |
| tag | `ModioListNode*` | Add a tag to the mod |

# Functions

## modioInitModCreator

```c++
void modioInitModCreator(ModioModCreator* mod_creator)
```

| Name | Type | Description |
| ---- | ---- | ----------- |
| mod_creator | `ModioModCreator*` | [[ModioModCreator]] object to customize |

## modioSetModCreatorVisible

```c++
void modioSetModCreatorVisible(ModioModCreator* mod_creator, bool visible)
```

| Name | Type | Description |
| ---- | ---- | ----------- |
| mod_creator | `ModioModCreator*` | [[ModioModCreator]] object to customize |
| visible | `u32` | Mod's visibility |

## modioSetModCreatorLogoPath

```c++
void modioSetModCreatorLogoPath(ModioModCreator* mod_creator, char* logo_path)
```

| Name | Type | Description |
| ---- | ---- | ----------- |
| mod_creator | `ModioModCreator*` | [[ModioModCreator]] object to customize |
| logo_path | `char*` | Logo local path |

## modioSetModCreatorName

```c++
void modioSetModCreatorName(ModioModCreator* mod_creator, char* name)
```

| Name | Type | Description |
| ---- | ---- | ----------- |
| mod_creator | `ModioModCreator*` | [[ModioModCreator]] object to customize |
| name | `char*` | Name of the mod |

## modioSetModCreatorNameid

```c++
void modioSetModCreatorNameid(ModioModCreator* mod_creator, char* name_id)
```

| Name | Type | Description |
| ---- | ---- | ----------- |
| mod_creator | `ModioModCreator*` | [[ModioModCreator]] object to customize |
| name_id | `char*` | Unique SEO-friendly mod uri |

## modioSetModCreatorSummary

```c++
void modioSetModCreatorSummary(ModioModCreator* mod_creator, char* summary)
```

| Name | Type | Description |
| ---- | ---- | ----------- |
| mod_creator | `ModioModCreator*` | [[ModioModCreator]] object to customize |
| summary | `char*` | Brief summary of the mod |

## modioSetModCreatorDescription

```c++
void modioSetModCreatorDescription(ModioModCreator* mod_creator, char* description)
```

| Name | Type | Description |
| ---- | ---- | ----------- |
| mod_creator | `ModioModCreator*` | [[ModioModCreator]] object to customize |
| description | `char*` | Description of the mod |

## modioSetModCreatorHomepage

```c++
void modioSetModCreatorHomepage(ModioModCreator* mod_creator, char* homepage)
```

| Name | Type | Description |
| ---- | ---- | ----------- |
| mod_creator | `ModioModCreator*` | [[ModioModCreator]] object to customize |
| homepage | `char*` | Mod homepage URL |

## modioSetModCreatorMetadataBlob

```c++
void modioSetModCreatorMetadataBlob(ModioModCreator* mod_creator, char* metadata_blob)
```

| Name | Type | Description |
| ---- | ---- | ----------- |
| mod_creator | `ModioModCreator*` | [[ModioModCreator]] object to customize |
| metadata_blob | `char*` | Metadata for the mod |

## modioAddModCreatorTag

```c++
void modioAddModCreatorTag(ModioModCreator* mod_creator, char* tag)
```

| Name | Type | Description |
| ---- | ---- | ----------- |
| mod_creator | `ModioModCreator*` | [[ModioModCreator]] object to customize |
| tag | `char*` | Add a tag to the mod |

## modioFreeModCreator

```c++
void modioFreeModCreator(ModioModCreator* mod_creator)
```

| Name | Type | Description |
| ---- | ---- | ----------- |
| mod_creator | `ModioModCreator*` | [[ModioModCreator]] object to customize |