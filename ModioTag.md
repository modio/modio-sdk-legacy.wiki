The ModioTag object is returned by the [[Mods (C compatible)]] and [[Tags (C compatible)]] functions. They represent tags corresponding to the mods.

```c++
struct ModioTag
{
  u32 date_added;
  char* name;
};
```
API schema: [Mod Tag Object](https://docs.mod.io/#mod-tag-object)

C++ wrapper: [[modio::Tag]]

| Name | Type | Description |
| ---- | ---- | ----------- |
| date_added | `u32` | Unix timestamp of when tag was applied |
| name | `char*` | The contents of the tag |