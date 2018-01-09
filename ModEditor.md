Object needed to create and update [[Mods]].

# ModEditor

```c++
ModEditor::ModEditor()
```

ModEditor constructor.

# setVisible

```c++
void ModEditor::setLogoPath(u32 visible)
```

| Name | Type | Description |
| ---- | ---- | ----------- |
| visible | `u32` | Mod's visibility. |

## Mod visible states

| Name | Value | Description |
| ---- | ---- | ----------- |
| `MODIO_HIDDEN` | 0 | Resource is hidden and only returned via the [[Mods#getusermods]] method for the authenticated user. |
| `MODIO_PUBLIC` | 1 | Resource is visible and returned via all functions. |

# setStatus

```c++
void ModEditor::setStatus(u32 status)
```

| Name | Type | Description |
| ---- | ---- | ----------- |
| status | `u32` | Mod's status. |

## Mod states

| Name | Value | Description |
| ---- | ---- | ----------- |
| `MODIO_NOT_ACCEPTED` | 0 | Resource is not accepted and only returned via the [[Mods#getusermods]] method for the authenticated user. |
| `MODIO_ACCEPTED` | 1 | Resource is accepted and returned via all endpoints. |
| `MODIO_ARCHIVED` | 2 | Resource is accepted (but flagged as out of date/incompatible) and returned via all endpoints. |
| `MODIO_DELETED`  | 3 | Resource is deleted and only returned via the [[Mods#getusermods]] for the authenticated user. |

# setName

```c++
void ModEditor::setName(const std::string& name)
```

| Name | Type | Description |
| ---- | ---- | ----------- |
| name | `const std::string&` | Name of the mod. |

# setNameid

```c++
void ModEditor::setNameid(const std::string& nameid)
```

| Name | Type | Description |
| ---- | ---- | ----------- |
| nameid | `const std::string&` | Unique SEO-friendly mod uri. |

# setSummary

```c++
void ModEditor::setSummary(const std::string& summary)
```

| Name | Type | Description |
| ---- | ---- | ----------- |
| summary | `const std::string&` | Brief summary of the mod. |

# setDescription

```c++
void ModEditor::setDescription(const std::string& description)
```

| Name | Type | Description |
| ---- | ---- | ----------- |
| description | `const std::string&` | Description of the mod. |

# setHomepage

```c++
void ModEditor::setHomepage(const std::string& homepage)
```

| Name | Type | Description |
| ---- | ---- | ----------- |
| homepage | `const std::string&` | Mod homepage URL. |

# setModfile

```c++
void ModEditor::setModfile(u32 modfile)
```

| Name | Type | Description |
| ---- | ---- | ----------- |
| modfile | `u32` | Modfile asociated. |

# setMetadata

```c++
void ModEditor::setMetadataBlob(const std::string& metadata_blob)
```

| Name | Type | Description |
| ---- | ---- | ----------- |
| metadata_blob | `const std::string&` | Metadata for the mod. |