Object needed to create and update [[Mods (C compatible)]]. Instead of editing the struct directly, we recommend you customize it using the ModioModEditor [functions](#functions).

```c++
struct ModioModEditor
{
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

## modioInitModEditor

```c++
void modioInitModEditor(ModioModEditor* mod_editor)
```

| Name | Type | Description |
| ---- | ---- | ----------- |
| mod_editor | `ModioModEditor*` | [[ModioModEditor]] object to customize |

## modioSetModEditorVisible

```c++
void modioSetModEditorVisible(ModioModCreator* mod_creator, u32 visible)
```

| Name | Type | Description |
| ---- | ---- | ----------- |
| mod_creator | `ModioModCreator*` | [[ModioModCreator]] object to customize |
| visible | `u32` | Mod's visibility |

## modioSetModEditorStatus

```c++
void modioSetModEditorStatus(ModioModCreator* mod_creator, u32 visible)
```

| Name | Type | Description |
| ---- | ---- | ----------- |
| mod_creator | `ModioModCreator*` | [[ModioModCreator]] object to customize |
| visible | `u32` | Mod's visibility |

## modioSetModEditorName

```c++
void modioSetModEditorName(ModioModEditor* mod_editor, char* name)
```

| Name | Type | Description |
| ---- | ---- | ----------- |
| mod_editor | `ModioModEditor*` | [[ModioModEditor]] object to customize |
| name | `char*` | Name of the mod |

## modioSetModEditorNameid

```c++
void modioSetModEditorNameid(ModioModEditor* mod_editor, char* name_id)
```

| Name | Type | Description |
| ---- | ---- | ----------- |
| mod_editor | `ModioModEditor*` | [[ModioModEditor]] object to customize |
| name_id | `char*` | Unique SEO-friendly mod uri |

## modioSetModEditorSummary

```c++
void modioSetModEditorSummary(ModioModEditor* mod_editor, char* summary)
```

| Name | Type | Description |
| ---- | ---- | ----------- |
| mod_editor | `ModioModEditor*` | [[ModioModEditor]] object to customize |
| summary | `char*` | Brief summary of the mod |

## modioSetModEditorDescription

```c++
void modioSetModEditorDescription(ModioModEditor* mod_editor, char* description)
```

| Name | Type | Description |
| ---- | ---- | ----------- |
| mod_editor | `ModioModEditor*` | [[ModioModEditor]] object to customize |
| description | `char*` | Description of the mod |

## modioSetModEditorHomepage

```c++
void modioSetModEditorHomepage(ModioModEditor* mod_editor, char* homepage)
```

| Name | Type | Description |
| ---- | ---- | ----------- |
| mod_editor | `ModioModEditor*` | [[ModioModEditor]] object to customize |
| homepage | `char*` | Mod homepage URL |

## modioSetModEditorModfile

```c++
void modioSetModEditorModfile(ModioModCreator* mod_creator, u32 modfile)
```

| Name | Type | Description |
| ---- | ---- | ----------- |
| mod_creator | `ModioModCreator*` | [[ModioModCreator]] object to customize |
| modfile | `u32` | Modfile unique identifier |

## modioSetModEditorMetadataBlob

```c++
void modioSetModEditorMetadataBlob(ModioModEditor* mod_editor, char* metadata_blob)
```

| Name | Type | Description |
| ---- | ---- | ----------- |
| mod_editor | `ModioModEditor*` | [[ModioModEditor]] object to customize |
| metadata_blob | `char*` | Metadata for the mod |

## modioFreeModEditor

```c++
void modioFreeModEditor(ModioModEditor* mod_editor)
```

| Name | Type | Description |
| ---- | ---- | ----------- |
| mod_editor | `ModioModEditor*` | [[ModioModEditor]] object to customize |