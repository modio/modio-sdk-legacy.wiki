API schema: [Mod Tag Object](https://docs.mod.io/#mod-tag-object)

C++ wrapper: [[Tag]]

```c++
struct ModioTag
{
  u32 date_added;
  char* name;
};
```

The ModioTag object is returned by the [[Mods]] and [[Tags]] functions. They represent tags corresponding to the mods.

| Name | Type | Description |
| ---- | ---- | ----------- |
| date_added | `u32` | Unix timestamp of when tag was applied |
| name | `char*` | The contents of the tag |