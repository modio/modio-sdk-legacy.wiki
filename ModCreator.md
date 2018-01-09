Object needed to create and update [[Mods]].

# ModCreator

```c++
ModCreator::ModCreator()
```

ModCreator constructor.

# setVisible

```c++
void ModCreator::setVisible(u32 visible)
```

| Name | Type | Description |
| ---- | ---- | ----------- |
| visible | `u32` | Mod's visibility. |

## Mod visible states

| Name | Value | Description |
| ---- | ---- | ----------- |
| `MODIO_HIDDEN` | 0 | Resource is hidden and only returned via the [[Mods#getusermods]] method for the authenticated user. |
| `MODIO_PUBLIC` | 1 | Resource is visible and returned via all functions. |

# setLogoPath

```c++
void ModCreator::setLogoPath(const std::string& logo_path)
```

| Name | Type | Description |
| ---- | ---- | ----------- |
| logo_path | `const std::string&` | Logo local path. |

# setName

```c++
void ModCreator::setName(const std::string& name)
```

| Name | Type | Description |
| ---- | ---- | ----------- |
| name | `const std::string&` | Name of the mod. |

# setNameid

```c++
void ModCreator::setNameid(const std::string& nameid)
```

| Name | Type | Description |
| ---- | ---- | ----------- |
| nameid | `const std::string&` | Unique SEO-friendly mod uri. |

# setSummary

```c++
void ModCreator::setSummary(const std::string& summary)
```

| Name | Type | Description |
| ---- | ---- | ----------- |
| summary | `const std::string&` | Brief summary of the mod. |

# setDescription

```c++
void ModCreator::setDescription(const std::string& description)
```

| Name | Type | Description |
| ---- | ---- | ----------- |
| description | `const std::string&` | Description of the mod. |

# setHomepage

```c++
void ModCreator::setHomepage(const std::string& homepage)
```

| Name | Type | Description |
| ---- | ---- | ----------- |
| homepage | `const std::string&` | Mod homepage URL. |

# setMetadata

```c++
void ModCreator::setMetadataBlob(const std::string& metadata_blob)
```

| Name | Type | Description |
| ---- | ---- | ----------- |
| metadata_blob | `const std::string&` | Metadata for the mod. |

# addTag

```c++
void ModCreator::addTag(const std::string& tag)
```

| Name | Type | Description |
| ---- | ---- | ----------- |
| tag | `const std::string&` | Add a tag to the mod. |