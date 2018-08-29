Object needed to update a [[modio::Mod]] using the [[editMod|Mods#editmod]] function.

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
| visible | `u32` | [[Mod visibility]] value. |

# setMaturityOption

```c++
void ModEditor::setMaturityOption(u32 maturity_option)
```

| Name | Type | Description |
| ---- | ---- | ----------- |
| maturity_option | `u32` | [[Maturity option]] value. |

# setStatus

```c++
void ModEditor::setStatus(u32 status)
```

| Name | Type | Description |
| ---- | ---- | ----------- |
| status | `u32` | [[Status]] value. |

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