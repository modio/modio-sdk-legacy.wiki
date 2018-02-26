The InstalledMod structure is returned by the [[Downloads]] functions. They represent mods locally installed by the mod.io users.

```c++
class InstalledMod
{
public:
  u32 mod_id;
  u32 modfile_id;
  u32 updated_at;
  std::string path;
  Mod mod;
};
```

API schema: [Mod Object](https://docs.mod.io/#mod-object)

C compatible base object: [[ModioMod]]

| Name | Type | Description |
| ---- | ---- | ----------- |
| mod_id     | `u32` | Unique mod identifier. |
| modfile_id | `u32` | Unique modfile identifier. |
| updated_at | `u32` | Unix timestamp of date mod was updated. |
| path       | `std::string` | Local directory installation path. |
| mod        | `modio::Mod` | [[Mod]] object stored on cache. |