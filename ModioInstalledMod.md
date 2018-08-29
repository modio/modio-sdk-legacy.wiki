The ModioInstalledMod structure is handled by the [[Downloads (C compatible)]] functions. They represent mods locally installed.

```c++
struct ModioInstalledMod
{
  u32 mod_id;
  u32 modfile_id;
  u32 updated_at;
  char* path;
  ModioMod mod;
};
```

API schema: n/a

C++ Wrapper: [[modio::InstalledMod]]

| Name | Type | Description |
| ---- | ---- | ----------- |
| mod_id     | `u32` | Unique mod identifier. |
| modfile_id | `u32` | Unique modfile identifier. |
| updated_at | `u32` | Unix timestamp of date mod was updated. |
| path       | `char*` | Local directory installation path. |
| mod        | `ModioMod` | [[ModioMod]] object stored on cache. |