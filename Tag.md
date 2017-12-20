The ModioTag object is returned by the [[Mods]] and [[Tags]] functions. They represent tags corresponding to the mods.

```c++
class Tag
{
public:
  u32 date_added;
  std::string name;
};
```

API schema: [Mod Tag Object](https://docs.mod.io/#mod-tag-object)

C compatible base object: [[ModioTag]]

| Name | Type | Description |
| ---- | ---- | ----------- |
| date_added | `u32` | Unix timestamp of when tag was applied |
| name | `std::string` | The contents of the tag |